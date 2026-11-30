# X-Emulators ~ "Xemu" / Binary distribution

This is the **binary** distribution of Xemu (**20261201000814**) for **MacOS**. For the source code, further
information and instructions, wiki, issue page, etc, please visit
https://github.com/lgblgblgb/xemu

This is from the **next branch** (see below "MASTER"), for regular usage you "should" use **master**.

## Binary versions for **MASTER** (what regular users may prefer):

* Windows 32/64 bit binaries: https://github.com/lgblgblgb/xemu-binaries/tree/binary-windows-master
* MacOS binaries: https://github.com/lgblgblgb/xemu-binaries/tree/binary-osx-master
* Ubuntu Linux DEB packages: https://github.com/lgblgblgb/xemu-binaries/tree/binary-linux-master

## Binary versions for **next**:

* Windows 32/64 bit binaries: https://github.com/lgblgblgb/xemu-binaries/tree/binary-windows-next
* MacOS binaries: https://github.com/lgblgblgb/xemu-binaries/tree/binary-osx-next
* Ubuntu Linux DEB packages: https://github.com/lgblgblgb/xemu-binaries/tree/binary-linux-next

## Information section

These versions are built automatically on deployment request on Travis CI. Even this README ...


* **BUILD_COMMIT = https://github.com/lgblgblgb/xemu/commit/e5125e3d0dda2ff855161d813007ab7ff9481316**
* **BUILD_DATE = Mon Nov 30 23:19:02 UTC 2026**
* **BUILD_GIT_REMOTE = https://github.com/lgblgblgb/xemu (branch: next)**
* **BUILD_LOG_URL = https://github.com/lgblgblgb/xemu/actions/runs/46535117192**
* **BUILD_OS = (darwin) Darwin sjc20-bb656-ee367bd2-df73-45b2-bbf0-9992117c97ac-9A21EE156F0F.local 24.6.0 Darwin Kernel Version 24.6.0: Tue Jul 21 20:50:07 PDT 2026; root:xnu-11417.140.69.711.44~1/RELEASE_X86_64 x86_64**
* **BUILD_TARGET = MacOS**
* **BUILD_UPTIME = 23:19  up 4 mins, 1 user, load averages: 11.11 18.59 10.10**
* GITHUB_ACTION = __run_14
* GITHUB_ACTIONS = true
* GITHUB_ACTOR = lgblgblgb
* GITHUB_API_URL = https://api.github.com
* GITHUB_ARTIFACTS_LIST = /Users/runner/work/_temp/_runner_file_commands/artifacts_list_872e644f-9efa-45a3-bfa8-6f52b01563ba
* GITHUB_ARTIFACTS = /Users/runner/work/_temp/_runner_file_commands/artifacts_872e644f-9efa-45a3-bfa8-6f52b01563ba
* GITHUB_ENV = /Users/runner/work/_temp/_runner_file_commands/set_env_872e644f-9efa-45a3-bfa8-6f52b01563ba
* GITHUB_EVENT_NAME = push
* GITHUB_GRAPHQL_URL = https://api.github.com/graphql
* GITHUB_JOB = macos
* GITHUB_OUTPUT = /Users/runner/work/_temp/_runner_file_commands/set_output_872e644f-9efa-45a3-bfa8-6f52b01563ba
* GITHUB_REF_NAME = next
* GITHUB_REF_PROTECTED = false
* GITHUB_REF_TYPE = branch
* GITHUB_REF = refs/heads/next
* GITHUB_REPOSITORY_OWNER = lgblgblgb
* GITHUB_REPOSITORY = lgblgblgb/xemu
* GITHUB_RETENTION_DAYS = 90
* GITHUB_RUN_ATTEMPT = 1
* GITHUB_RUN_NUMBER = 1069
* GITHUB_SERVER_URL = https://github.com
* GITHUB_STATE = /Users/runner/work/_temp/_runner_file_commands/save_state_872e644f-9efa-45a3-bfa8-6f52b01563ba
* GITHUB_STEP_SUMMARY = /Users/runner/work/_temp/_runner_file_commands/step_summary_872e644f-9efa-45a3-bfa8-6f52b01563ba
* GITHUB_TRIGGERING_ACTOR = lgblgblgb
* GITHUB_WORKFLOW_REF = lgblgblgb/xemu/.github/workflows/main.yml@refs/heads/next
* GITHUB_WORKFLOW = CI
* GITHUB_WORKSPACE = /Users/runner/work/xemu/xemu
* TRAVIS_BRANCH = next
* TRAVIS_COMMIT = e5125e3d0dda2ff855161d813007ab7ff9481316
* TRAVIS_JOB_WEB_URL = https://github.com/lgblgblgb/xemu/actions/runs/46535117192
* TRAVIS_OS_NAME = darwin
* TRAVIS_PULL_REQUEST = false
* TRAVIS_REPO_SLUG = lgblgblgb/xemu

## Commit log (last 10)

    commit e5125e3d0dda2ff855161d813007ab7ff9481316
    Author: LGB (Gabor Lenart) <lgblgblgb@gmail.com>
    Date:   Mon Nov 30 22:59:22 2026 +0000
    
        MEGA65: fix CIA SID POTX/Y line selection #451
        
        Thanks @godot64 to report the problem.
        
        [DEPLOYMENT]
    
    commit dffef211ee80d611c4b909c3a1b75bfc5953a381
    Author: LGB (Gabor Lenart) <lgblgblgb@gmail.com>
    Date:   Mon Nov 30 20:51:17 2026 +0000
    
        MEGA65: eth emu works on Linux /w ethertap #242
    
    commit dee5189c512c1e540241725258e8a08626379da7
    Author: LGB (Gabor Lenart) <lgblgblgb@gmail.com>
    Date:   Wed Nov 04 22:37:45 2026 +0000
    
        CORE: additional pref-dir relocation ways
        
        ... untested
        
        [DEPLOYMENT]
    
    commit 2a2130bc535b86eb99ad9e43cfe1387989f64bdc
    Author: LGB (Gabor Lenart) <lgblgblgb@gmail.com>
    Date:   Wed Nov 04 22:17:07 2026 +0000
    
        CORE: ignore SIGPIPE signal
    
    commit 4e0b454feaeefd51858f8cfac8bc3a4793e5003d
    Author: LGB (Gabor Lenart) <lgblgblgb@gmail.com>
    Date:   Wed Nov 04 22:08:46 2026 +0000
    
        MEGA65: Multi-fire-button joystick emulation #415
        
        ... and some joystick port selection cleanup
    
    commit 8111b31e833029f26caab299a10e4a38046ea2fe
    Author: LGB (Gabor Lenart) <lgblgblgb@gmail.com>
    Date:   Wed Nov 04 21:35:38 2026 +0000
    
        CORE: Avoid to write template cfgs in some cases
    
    commit 1b0011d3b474ed732798f66c45eb0280ee40a0be
    Author: LGB (Gabor Lenart) <lgblgblgb@gmail.com>
    Date:   Fri Oct 30 12:50:59 2026 +0000
    
        PROJECT: Refined guidelines and no-AI policy
    
    commit f0a711c5a46f49929132ac2272d564cd143d68e6
    Author: LGB (Gabor Lenart) <lgblgblgb@gmail.com>
    Date:   Sun Oct 11 17:44:24 2026 +0000
    
        BUILD: trying to build multi-arch MacOS binaries
        
        Also, upgrade Ubuntu Linux used for Linux and Windows cross compilation,
        from 24.04 to 26.04
        
        [DEPLOYMENT]
    
    commit 042400177af3d773732763d731f2fcc4316d8322
    Author: LGB (Gabor Lenart) <lgblgblgb@gmail.com>
    Date:   Mon Sep 28 20:29:10 2026 +0000
    
        MEGA65: add missing emutools fn's for future use
    
    commit 48f6586fa99e5574a95d87e0374ff9664c08b8e1
    Author: LGB (Gabor Lenart) <lgblgblgb@gmail.com>
    Date:   Mon Sep 28 20:03:11 2026 +0000
    
        MEGA65: fix buf overflow on screen cmd injection
        
        The issue has been originally reported by ctalkobt on Discord
    
