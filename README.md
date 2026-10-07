# academic-library-self-service-kiosk
Repurposing retired hardware into self-service research kiosks for an academic library.

> **Note:** This repository documents the architecture and design of a production system. Implementation code is intentionally omitted since it runs on internal institutional infrastructure. What follows is the engineering case study.

## Project Overview

This project was created to address a practical need within an academic library: students did not have dedicated self-service kiosks where they could independently search the library catalog, databases, and other research resources.

Purchasing purpose-built kiosk hardware or commercial kiosk systems was not financially practical, so the goal was to develop a solution using equipment and software that were already available.

Rather than purchasing new computers, I repurposed several older mini desktop computers that had been removed from regular service and were scheduled for electronic waste disposal. These systems became dedicated library research kiosks using Linux and open-source software.

The result was a low-cost, reusable kiosk platform that provided students with convenient access to library resources while extending the useful life of existing hardware.

## The Problem

The library needed a way for students to quickly search for resources without requiring them to use a staff workstation or locate a full public computer.

Ideally, students would be able to walk up to a kiosk and immediately access the library's primary research tools.

There were several constraints:

* There was limited funding available for purchasing dedicated kiosk systems.
* The kiosks needed to be simple enough for anyone to use without instructions.
* Students needed access to multiple library resources rather than a single static webpage.
* The computers needed to automatically return to a clean starting state after use.
* Previous users' browsing sessions and authentication information could not remain available for the next user.
* Users needed to be prevented from turning the kiosks into unrestricted public computers.
* The system needed to operate reliably without requiring staff to constantly restart or maintain it.
* The solution needed to be repeatable so additional kiosks could be deployed later.

At the same time, the library had older mini desktop computers that were no longer being used and were scheduled to be discarded.

That created an opportunity to solve both problems at once.

## The Solution

I repurposed the retired mini desktop computers into dedicated self-service research kiosks.

Each system was rebuilt using Debian Linux and configured specifically for kiosk use. Firefox serves as the primary interface and automatically launches into the library's research environment when the computer starts.

The kiosks provide students with direct access to resources such as the library catalog, discovery tools, databases, and other research services while limiting access to unrelated websites and operating system functions.

Instead of behaving like a traditional public computer, each machine functions as a dedicated appliance.

A student can walk up to the kiosk, search for a book, article, database, or other library resource, and then leave without needing to manually log out or reset the computer.

## Designing the Kiosk Environment

One of the main goals was to make the system feel as simple as possible to the person using it.

The underlying computer and operating system are largely invisible during normal use. When the machine starts, it automatically launches the browser and loads the library's starting page.

The browser interface was customized so students could navigate between library resources while reducing their ability to browse outside of the intended environment.

Tabs remain available because many research databases and discovery tools legitimately open resources in new tabs. At the same time, unnecessary browser controls and direct navigation options are restricted.

This required balancing usability with kiosk security. Restricting the browser too heavily could interfere with legitimate research tools, while leaving too much functionality available would effectively turn the kiosk into an unrestricted computer.

## Automatic Session Reset

Privacy was another important consideration.

Because the kiosks are shared by many students, one user's session should never remain available to the next person.

The kiosk environment was therefore designed to periodically reset the browser automatically. This returns the machine to the library's starting page and clears the previous browsing session.

This means that even if someone walks away without closing tabs or signing out of a resource, the kiosk eventually restores itself to a clean state without requiring staff intervention.

The reset process also helps keep the kiosks reliable over long periods of continuous use.

## Automatic Recovery

During testing, I encountered situations where Firefox could occasionally start incorrectly or display a blank browser window.

For a normal workstation this would be a minor inconvenience, but for a public kiosk it could make the computer effectively unusable until a staff member noticed the problem.

I modified the kiosk environment so that the browser could automatically restart and recover from these situations.

The goal was for the kiosks to require as little day-to-day staff attention as possible.

## Supporting Real Library Research

A kiosk that only displays a homepage is relatively easy to build. A more difficult challenge was ensuring that actual library research workflows continued to function.

Modern academic library websites often connect users to many separate platforms and external services. Search results, databases, authentication systems, and discovery tools may redirect users or open content in additional browser tabs.

The kiosk therefore needed to allow those legitimate workflows while still preventing general-purpose web browsing.

I tested the system against the library's major research tools and adjusted the configuration so students could move naturally between supported resources without gaining unrestricted access to the computer.

## Reusing Existing Hardware

The hardware used for the project had originally been removed from regular service and was scheduled for electronic waste disposal.

Instead of discarding those computers and purchasing new kiosk systems, I evaluated the existing hardware and determined that it was still more than capable of performing a focused task such as web-based library searching.

Because the machines only needed to run a lightweight Linux environment and web browser, they could continue to provide useful service even though they were no longer considered appropriate as general-purpose staff computers.

This significantly reduced the cost of the project while also extending the useful life of existing equipment.

Because all five kiosks were built from hardware already slated for disposal, the project required zero new computer purchases: five self-service kiosks for essentially the cost of staff time.

## Repeatable Deployment

Once the kiosk configuration was working reliably, I standardized the installation process so the same environment could be deployed to additional computers.

Rather than configuring every machine manually from the beginning, the deployment process was designed to reproduce the same kiosk behavior across multiple systems.

This makes it possible to replace a kiosk or expand the number of kiosks without having to redesign the environment each time.

It also makes future troubleshooting easier because the systems share a consistent configuration.

## Technologies Used

The project primarily involved:

* Debian Linux
* Firefox
* Linux system administration
* Browser kiosk configuration
* Automated startup and recovery
* Session management
* System services and automation
* Hardware repurposing
* Deployment standardization
* Troubleshooting and testing

The project intentionally relied heavily on open-source software, allowing the kiosk environment to be built without purchasing additional operating system or kiosk-management licenses.

## Result

The final result was a set of dedicated self-service library research kiosks created almost entirely from equipment that otherwise would have been discarded.

Five kiosks are currently deployed and in daily use by students.

Students gained convenient access to library search tools and research resources, while the library avoided the expense of purchasing dedicated kiosk hardware.

The kiosks automatically start into the appropriate environment, periodically clear previous sessions, recover from common browser problems, and restrict the computers to their intended purpose.

What began as a hardware reuse opportunity ultimately became a standardized kiosk platform that could be deployed to additional systems as needed.

## Key Takeaways

This project combined hardware repurposing, Linux administration, browser configuration, automation, privacy considerations, and usability design.

The technical challenge was not simply getting a webpage to appear on an old computer. The larger challenge was creating a system that could operate as a reliable public appliance: simple for students to use, difficult to misuse, respectful of user privacy, inexpensive to deploy, and maintainable by library staff.

It also demonstrated how equipment that may no longer be suitable for traditional desktop use can still be valuable when it is repurposed for a focused role.
