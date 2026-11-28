# Reply greeting (tag: `reply-greeting`)

Added 2026-11-28 by the owner; clarified 2026-11-29. Applies to every reply in this repository.

1. Start every reply with a greeting, then give the answer.
2. Format: `Hi, <OS>/<project>:`
   - `<OS>`: the operating system of the session (`macOS`, `Windows`, `Linux`).
   - `<project>`: the folder name of the Git project being worked on, that is, the last path component of the
     repository root (`basename "$(git rev-parse --show-toplevel)"`, run inside the project).
   - It is **not** the folder where the agent process was launched. Agents are often launched in a parent folder and
     then `cd` into the project. A subfolder of the project is not used either.
3. Example: an agent launched in a parent folder `workspace/` runs `cd workspace/CYLTabBarController`. Its reply
   starts with `Hi, macOS/CYLTabBarController:`. `Hi, macOS/workspace:` is wrong.
