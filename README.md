# X-Emulators ~ "Xemu" / Binary distribution

This is the **binary** distribution of Xemu (**20261205130457**) for **Windows**. For the source code, further
information and instructions, wiki, issue page, etc, please visit
https://github.com/lgblgblgb/xemu









## Binary versions for **master**:

* Windows 32/64 bit binaries: https://github.com/lgblgblgb/xemu-binaries/tree/binary-windows-master
* MacOS binaries: https://github.com/lgblgblgb/xemu-binaries/tree/binary-osx-master
* Ubuntu Linux DEB packages: https://github.com/lgblgblgb/xemu-binaries/tree/binary-linux-master

## Information section

These versions are built automatically on deployment request on Travis CI. Even this README ...


* **BUILD_COMMIT = https://github.com/lgblgblgb/xemu/commit/e2a668f809b6e7ab12d689a82d773ff35a0ea002**
* **BUILD_DATE = Sat Dec  5 12:27:21 UTC 2026**
* **BUILD_GIT_REMOTE = https://github.com/lgblgblgb/xemu (branch: master)**
* **BUILD_LOG_URL = https://github.com/lgblgblgb/xemu/actions/runs/47519563260**
* **BUILD_OS = (linux) Linux runnervm5g69j 7.0.0-1020-azure #21-Ubuntu SMP PREEMPT Tue Oct 27 22:34:38 UTC 2026 x86_64 GNU/Linux**
* **BUILD_TARGET = Windows**
* **BUILD_UPTIME =  12:27:21 up 2 min,  0 users,  load average: 3.82, 1.36, 0.49**
* GITHUB_ACTION = __run_19
* GITHUB_ACTIONS = true
* GITHUB_ACTOR = lgblgblgb
* GITHUB_API_URL = https://api.github.com
* GITHUB_ARTIFACTS = /home/runner/work/_temp/_runner_file_commands/artifacts_b8b11b71-aae2-4c77-8513-9c37f9363b37
* GITHUB_ARTIFACTS_LIST = /home/runner/work/_temp/_runner_file_commands/artifacts_list_b8b11b71-aae2-4c77-8513-9c37f9363b37
* GITHUB_ENV = /home/runner/work/_temp/_runner_file_commands/set_env_b8b11b71-aae2-4c77-8513-9c37f9363b37
* GITHUB_EVENT_NAME = workflow_dispatch
* GITHUB_GRAPHQL_URL = https://api.github.com/graphql
* GITHUB_JOB = linux-for-windows
* GITHUB_OUTPUT = /home/runner/work/_temp/_runner_file_commands/set_output_b8b11b71-aae2-4c77-8513-9c37f9363b37
* GITHUB_REF = refs/heads/master
* GITHUB_REF_NAME = master
* GITHUB_REF_PROTECTED = false
* GITHUB_REF_TYPE = branch
* GITHUB_REPOSITORY = lgblgblgb/xemu
* GITHUB_REPOSITORY_OWNER = lgblgblgb
* GITHUB_RETENTION_DAYS = 90
* GITHUB_RUN_ATTEMPT = 1
* GITHUB_RUN_NUMBER = 1075
* GITHUB_SERVER_URL = https://github.com
* GITHUB_STATE = /home/runner/work/_temp/_runner_file_commands/save_state_b8b11b71-aae2-4c77-8513-9c37f9363b37
* GITHUB_STEP_SUMMARY = /home/runner/work/_temp/_runner_file_commands/step_summary_b8b11b71-aae2-4c77-8513-9c37f9363b37
* GITHUB_TRIGGERING_ACTOR = lgblgblgb
* GITHUB_WORKFLOW = CI
* GITHUB_WORKFLOW_REF = lgblgblgb/xemu/.github/workflows/main.yml@refs/heads/master
* GITHUB_WORKSPACE = /home/runner/work/xemu/xemu
* TRAVIS_BRANCH = master
* TRAVIS_COMMIT = e2a668f809b6e7ab12d689a82d773ff35a0ea002
* TRAVIS_JOB_WEB_URL = https://github.com/lgblgblgb/xemu/actions/runs/47519563260
* TRAVIS_OS_NAME = linux
* TRAVIS_PULL_REQUEST = false
* TRAVIS_REPO_SLUG = lgblgblgb/xemu

## Commit log (last 10)

    commit e2a668f809b6e7ab12d689a82d773ff35a0ea002
    Author: LGB <lgblgblgb@gmail.com>
    Date:   Sat Dec 05 12:04:57 2026 +0000
    
        Merge pull request #452 from lgblgblgb/next
        
        Merge branch next into master
    
    commit 4e3b0cd27485077ac3026d4f68c4a3b2f5d6194f
    Author: LGB (Gabor Lenart) <lgblgblgb@gmail.com>
    Date:   Wed Dec 02 18:27:25 2026 +0000
    
        MEGA65: POT-lines reading code cleanup #415
    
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
    
