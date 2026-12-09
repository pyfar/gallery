Triager Guidelines
==================

A **Triager** (also called Issue Manager) is responsible for managing issues and
pull requests in a specific package. The role does not require writing
code. Its purpose is to keep the issue and the pull request sections organized
so that Maintainers and Contributors can concentrate on development.


Scope
-----

- A Triager is responsible for **one package**. A person can be a Triager for
  several packages if they prefer, but each of these is a separate role that
  is assigned separately.
- A package can have **more than one** Triager.


Responsibilities
----------------

Both issues and PRs
~~~~~~~~~~~~~~~~~~~

- **Check the metadata:** the title (clear and specific), assignees, status,
  milestone, and links to related issues and PRs.
- **Apply labels:** every issue and every PR should be categorized with the
  appropriate label(s).
- **Close finished or declined items:** close an issue or PR if it is fully
  implemented or if the team has decided to close it (e.g., in the weekly
  meeting). Always leave a short comment with the reason and a link to the
  resolving PR or decision, and choose the matching close reason on GitHub
  (Done / Not planned / Duplicate).
- **Maintain the project board:** if the author has not done so, estimate the
  size and priority and put the item in the correct status column of the
  `project board <https://github.com/orgs/pyfar/projects/3>`_.
- **Follow up on inactive items:** if an item has had no activity for
  4 weeks, ask the author for an update in a comment and notify the
  Maintainer of the package.
- **Be welcoming:** thank first-time contributors, answer in a friendly tone,
  and point them to our
  `contribution guidelines <https://pyfar-gallery.readthedocs.io/en/latest/contribute/general/pr_workflow.html>`_
  if the pull request or issue does not meet the standards.

Pull requests
~~~~~~~~~~~~~

- **Request reviewers:** request the right reviewers and/or the team.
- **Check the issue references:** the PR description should reference the
  issue(s) it addresses.
- **Check the Development section:** GitHub closes an issue automatically
  after a PR is merged only if the issue is linked in the *Development*
  section of the PR (in the sidebar). Open the Development
  section and verify that it lists **the issue(s) the author intends to
  close, and no others**. If it does not, ask the author to correct the PR
  description or link the issue manually in the sidebar.
- **Check merge requirements:** the PR should pass all the CI checks.
  If it does not, briefly check which of the workflows failed and why. If the
  reason for the failure is the change introduced to the code or is not clear,
  ask the author to comment on it and fix it if possible.

Issues
~~~~~~

- **Check the package:** if the issue was opened in the wrong package, move it
  to the correct one or ask the author to do so.
- **Check reproducibility:** a bug report should contain the package and
  Python version, the operating system, steps to reproduce, and expected vs.
  actual behavior. If information is missing, ask for it in a comment and add
  the label ``[question]``.
- **Link duplicates and related issues:** search for related issues; close duplicates,
  referencing the original issue in the comment section.
- **Label good first issues:** add ``good first issue`` if the task is clearly
  described and does not require deep knowledge of the existing code. Ideally,
  add a short hint on where to start.


Requirements
------------

- **Required:** experience with GitHub issue and PR management (labels,
  milestones, assignees, project boards).
- **Recommended:** basic familiarity with the package and its ecosystem.
- **Helpful, not required:** programming experience. It makes it easier to
  judge whether a bug report is reproducible and to estimate the size of a
  task. If you are unsure, ask a Maintainer or Developer for help.


How to become a Triager
-----------------------

Write a message in the ``/general`` channel in 
`Slack <https://join.slack.com/t/pyfar/shared_invite/zt-2eacdhww2-iUiPnh_wuqg2zD939wL4kw>`_
and say which package you are interested in. The Community Manager or a Maintainer will get
in touch with you and answer your questions.

Stepping down
-------------

You can step down at any time. Please tell the Community Manager or a
Maintainer so that your tasks can be handed over.