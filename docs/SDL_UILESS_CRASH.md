# Host crash in SDL2 games — null `_pCandidateWnd` in `CUIPresenter::GetCurrentPage`

- **Status:** Fixed (2026-12-25), with an automated test. Confirmed in the game by the user on the same day.
- **Affected version:** 1.3.714.60611 (x64). The code line dates from 2013, so older versions are likely affected too.
- **Severity:** High (host process crash, unsaved data is lost)
- **Seen in:** Europa Universalis IV 1.37.5.0 (SDL2, statically linked)

## Symptom

1. Start the game, DIME is the active IME in Chinese mode.
2. Open any text input (here: the in-game console) and type root keys.
3. Game crashes (`閃退`) when the candidate list should show up.

Workaround: switch to the English keyboard before typing in the game.

## Crash data

From the game's minidump:

| Item | Value |
|---|---|
| Exception | `C0000005`, read of address `0x88` |
| Module | `DIME.dll` 1.3.714.60611, RVA `0x5FB50` |
| Instruction | `mov r11, qword ptr [r10+88h]`, `r10 = 0` |
| Call chain | DIME → `MSCTF.dll` → SDL2 code in `eu4.exe` → DIME |

```
5FB46  mov  r10, [rbx+18h]      ; r10 = this->_pCandidateWnd = nullptr
5FB4A  mov  dword ptr [rdx], 0  ; *pCurrentPage = 0   (inlined _GetCurrentPage)
5FB50  mov  r11, [r10+88h]      ; crash: _PageIndex.Count()
```

## Root cause

`src/UIPresenter.cpp`, `CUIPresenter::GetCurrentPage`:

```cpp
STDAPI CUIPresenter::GetCurrentPage(UINT *puPage)
{
	debugPrint(L"CUIPresenter::GetCurrentPage(), puPage =%d", _pCandidateWnd->_GetCurrentPage(puPage) );  // used here
    if (_pCandidateWnd == nullptr)                                                                       // checked here
    {
        *puPage = 0;
        return S_OK;
    }
    return _pCandidateWnd->_GetCurrentPage(puPage);
}
```

- `_pCandidateWnd` is used as a `debugPrint` argument before the null check.
- Release build is affected too. Without `DEBUG_PRINT`, `debugPrint` is an empty inline function, not an empty macro. The arguments are still evaluated.

### Why the pointer is null

`_StartCandidateList` calls `BeginUIElement()` first and creates the candidate window after that. Between the two, `_pCandidateWnd` is null.

- Normal apps: no one asks for the candidate data in this window, so no crash.
- SDL2 apps: SDL2 draws the candidate list by itself (TSF UILess mode). Its `ITfUIElementSink::BeginUIElement` handler reads the list at once, and calls `GetSelection`, `GetCount`, then `GetCurrentPage`. The first two have a proper null check. `GetCurrentPage` does not.

Note: any host which calls `GetCurrentPage` inside `BeginUIElement` can hit the same crash. It is not specific to this game.

## Fix

The null check now comes first. Upstream (jrywu/DIME) fixed the same line in e5fbff4 and d7053ff; the fork change is based on those.

The same upstream change also covers hosts that give DIME an empty (read-only) context instead of a real text store, which some games do. DIME then shows candidates without starting a composition, and sends the chosen text as keyboard input.

## Test

- Automated: `Issue156_CandidatePageBeforeWindowCreation` in `src/tests` calls `GetCurrentPage` before the candidate window exists. It expects `S_OK` and page `0`.
- Manual: type root keys in an SDL2 game text input. The game keeps running.

## Checked in the game

The user tested 1.3.726.61225 on 2026-12-25 with Europa Universalis IV: typing root keys no longer crashes the game, and the candidates show up.

Not tried in the game: Backspace while the candidate list is open. Automated tests cover it (`Fork_GameModeBackspace_RemovesRootsWithoutComposition` and `Fork_GameModeBackspace_CancelsCandidateList`). Other SDL2 games have not been tried either.
