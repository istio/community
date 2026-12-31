# Istio Community Roles

This document describes the set of roles individuals may have within the Istio community, the requirements of each role, and the privileges that each role grants.

* [Role summary](#role-summary)
* [Collaborator](#collaborator)
* [Member](#member)
* [Documentation Reviewer](#documentation-reviewer)
* [Maintainer](#maintainer)
* [Triager](#triager)
* [Lead](#lead)
* [Administrator](#administrator)
* [Activity and access reviews](#activity-and-access-reviews)

Transient roles

* [Release manager](#release-manager)
* [Sponsor](#sponsor)

## Role summary

Here is the set of roles we use within the Istio community, the general responsibilities expected by individuals in each role,
the requirements necessary to join or stay in a given role, and the concrete manifestation of the role in terms of permissions and
privileges.

<table>
    <tr>
      <td>Role</td>
      <td>Responsibilities</td>
      <td>Requirements</td>
      <td>Privileges</td>
    </tr>
    <tr>
      <td><a href="#collaborator">Collaborator</a></td>
      <td>Casual contributor to the project</td>
      <td>n/a</td>
      <td>
          <p>Outside collaborator of the GitHub Istio organization</p>
          <p>Can submit PRs</p>
          <p>Read and commenting permission on the Istio team drive</p>
      </td>
    </tr>
    <tr>
      <td><a href="#member">Member</a></td>
      <td>Regular active contributor in the community</td>
      <td>
          <p>Demonstrates meaningful contributions, genuine human engagement, and sponsorship by a member</p>
      </td>
      <td>
          <p>Member of the GitHub Istio organization</p>
          <p>Edit permission on the Istio team drive</p>
          <p>Triage permission on the Istio repos, allowing issues to be manipulated.</p>
      </td>
    </tr>
    <tr>
      <td><a href="#documentation-reviewer">Documentation Reviewer</a></td>
      <td>Content expert helping improve documentation quality.</td>
      <td>
        Highly experienced contributor to the Istio documentation.
      </td>
      <td>Like a member, plus:
          <p>Docs Maintainers and WG Leads prioritize approval of the content they reviewed.</p>
      </td>
    </tr>
    <tr>
      <td><a href="#maintainer">Maintainer</a></td>
      <td>Approve contributions from other members</td>
      <td>Highly experienced and active reviewer and contributor to an area</td>
      <td>Like a member, plus:
          <p>Able to approve code changes in GitHub</p>
          <p>Voting rights in the context of working group decision-making</p>
          <p>Responsible for making sure that release notes and upgrade notes get added to pull requests with user facing changes</p>
      </td>
    </tr>
    <tr>
      <td><a href="#triager">Triager</a></td>
      <td>
          <p>Triage incoming issues, set milestones, set labels</p>
      </td>
      <td>Appointed by the <a href="./TECH-OVERSIGHT-COMMITTEE.md">technical oversight committee</a></td>
      <td>Triage permissions on the Istio repos, allowing issues to be manipulated.</td>
    </tr>
    <tr>
      <td><a href="#lead">Lead</a></td>
      <td>
          <p>Set priorities for a functional area and approve proposals</p>
          <p>Triage incoming issues, set milestones, set labels</p>
          <p>Run their working group</p>
          <p>Write permission on the Istio repos.</p>
      </td>
      <td>Appointed by the <a href="./TECH-OVERSIGHT-COMMITTEE.md">technical oversight committee</a> as documented in <a href="./WORKING-GROUP-PROCESSES.md">Istio Working Group Processes</a></td>
      <td>Like a maintainer</td>
    </tr>
    <tr>
      <td><a href="#administrator">Administrator</a></td>
      <td>Manage & control permissions</td>
      <td>Appointed by the <a href="./TECH-OVERSIGHT-COMMITTEE.md">technical oversight committee</a></td>
      <td>
          <p>Admin privileges on varous Istio-related resources, as defined in <a href="./ADMINS-FOR-ISTIO.md">ADMINS-FOR-ISTIO</a></p>
      </td>
    </tr>
    <tr>
      <td><a href="#release-manager">Release manager</a></td>
      <td>Sheperd a release through to general availability</td>
      <td>Appointed by the <a href="./TECH-OVERSIGHT-COMMITTEE.md">technical oversight committee</a></td>
      <td></td>
    </tr>
    <tr>
      <td><a href="#sponsor">Sponsor</a></td>
      <td>Vouch for another GitHub user in order to let the user get more privilege within the project</td>
      <td>
          <p>Must have close interactions with the user</p>
      </td>
      <td>n/a</td>
    </tr>
  </table>

## Collaborator

Individuals may be added as an outside collaborator (with READ access) to a repo in the Istio GitHub organization without becoming a member.
This allows them to be assigned issues and PRs until they become a member, but will not allow tests to be run against their PRs automatically
nor allow them to interact with the PR bot.

### Requirements

* Working on some contribution to the project that would benefit from the ability to have PRs or Issues to be assigned to the contributor

* <a href="#sponsor">Sponsored</a> by 1 member

## Member

Established community members are expected to demonstrate their adherence to the principles in this document, familiarity with project
organization, roles, policies, procedures, conventions, etc., and technical and/or writing ability.

Members are continuously active contributors in the community. They can have issues and PRs assigned to them, participate in working group
meetings, and pre-submit tests are automatically run for their PRs. Members are expected to remain active contributors to the community.

All members are encouraged to help with the code review burden, although each PR must be reviewed by one or more official maintainers for
the area before being accepted into the source base.

### Requirements

* Demonstrates meaningful contributions to Istio within the last 6 months, with an understanding of the work
and engagement with reviewers or other community members. Contributions may include code, documentation,
reviews, issue triage, or working group participation; PR volume alone does not establish eligibility.

* Member of #contributors on the [Istio Slack](https://slack.istio.io)

* Actively contributing to 1 or more areas.

* [Sponsored](#sponsor) by at least 1 member who has directly interacted with the contributor and can vouch for
their understanding, engagement, and readiness for membership.

AI-assisted contributions are welcome when they follow the [contribution guidelines](CONTRIBUTING.md#use-of-generative-ai).
Submitting entirely AI-generated PRs does not, by itself, qualify for membership. Contributors must demonstrate
their own understanding, write their own descriptions and responses, and participate directly in discussions with reviewers.
Sponsors must assess this human engagement rather than treating a contribution count as sufficient evidence of trust.
This verification is especially important because membership allows pre-submit tests to run automatically on a member's PRs.

Members are expected to be active participants in the project on an on-going basis. If an individual doesn't contribute to the project for
a 180 day period, that individual may lose membership following an [activity and access review](#activity-and-access-reviews).
Maintainer inactivity is assessed using the one-year threshold in the [maintainer requirements](#maintainer).
On-going contributions include:

- Successfully merging pull requests
- Reviewing contributions and following up on feedback
- Triaging issues or pull requests
- Participating constructively in issue, pull request, design, or working group discussions
- Closing issues or pull requests
- Contributing documentation, release work, or community support

Activity is assessed by its substance and impact, not by event counts. Automated submissions or comments without meaningful
human involvement do not demonstrate continued engagement.

### Becoming a member

If you are interested in becoming a member and meet the requirements above, request membership by adding yourself to the members list under
[`org/members.yaml`](org/members.yaml). Submit a Pull Request with the change, fill out the pull request template, and include examples
of your contributions and human engagement. Ask your sponsor to confirm their support on the PR before it is approved.

### Responsibilities and privileges

* Responsive to issues and PRs assigned to them

* Active owner of code they have contributed (unless ownership is explicitly transferred)

    * Code is well tested

    * Tests consistently pass

    * Addresses bugs or issues discovered after code is accepted

Members who frequently contribute code are expected to proactively perform code reviews for the area that they are active in.

## Documentation Reviewer

A **Documentation Reviewer** is trusted to only approve
content that meets the acceptance criteria described in the
[contribution guides](https://istio.io/about/contribute/).

### Requirements

To become a **Reviewer**, contributors must meet the following **requirements**:

* Be a **Member** of the Istio community.
* Perform 5 substantial contributions to the `istio.io` repo. Substantial
  contributions include the following examples:

    * New content
    * Content reviews
    * Content improvements

* Demonstrate a solid commitment to documentation quality and use of our style
  guide.
* Be sponsored by an Istio Maintainer or WG Lead.

### Responsibilities

* Review PRs in `istio/istio.io` following the process described in the
  [How to review content](https://istio.io/about/contribute/github/#review) guide.
* Ensure the relevant technical Working Group is added as a reviewer and ensure
  a WG lead or maintainer has approved the PR.

### Privileges

* Content approved by a **Reviewer** gets prioritized by Maintainers and WG Leads.
* Reviewers can place a `pre-reviewed` label to notify the Docs WG Leads and
  Maintainers to expedite publication of the pre-reviewed content.

Content reviewers can't merge content into the `istio/istio.io` master; only
Docs Maintainers and WG Leads can merge content into master.

## Maintainer

Maintainers review and approve code contributions. While code review is focused on code quality and correctness,
approval is focused on holistic acceptance of a contribution including: backwards / forwards compatibility, adhering to API and flag
conventions, subtle performance and correctness issues, interactions with other parts of the system, etc. Maintainer status is scoped to a
part of the codebase and is reflected in a CODEOWNERS file.

### Requirements

The following apply to the part of the codebase for which one would be a maintainer:

* Member for at least 3 months

* Demonstrates a sustained record of meaningful contributions and ownership in the relevant area.
There is no minimum PR count; quality, impact, and follow through matter more than volume.

* Demonstrates technical judgment, including the ability to explain design trade-offs and assess compatibility,
testing, performance, and interactions with other parts of Istio.

* Performs thorough, holistic code reviews and helps contributors address feedback.

* Participates consistently in the relevant working group through technical discussions, issue triage, design reviews,
or other work that helps maintain the area.

* Must remain an active participant in the community by contributing
code, performing reviews, triaging issues, etc.

* Knowledgeable about the codebase

* Sponsored by a working group lead with no objections from other leads

The sponsoring lead should provide examples of these qualities when proposing a maintainer. AI-assisted work is evaluated
by the same standards: tools may support contributions, but cannot replace the candidate's judgment, accountability,
or direct participation in the community.

If a maintainer becomes inactive in the project for over a year, the individual will be asked to transition to an
emeritus maintainer through the [activity and access review](#activity-and-access-reviews) process.
Emeritus maintainers lose their ability to approve code contributions, but retain their voting rights
for up to one year. After one year, emeritus maintainers revert back to being normal members with no voting rights,
provided they continue to meet the membership requirements.

Maintainers contribute to the parts of the project they are responsible for by:

- Successfully merging pull requests
- Reviewing code and designs, including following up on feedback
- Triaging issues or pull requests
- Closing issues or pull requests
- Participating in working group discussions, mentoring contributors, or supporting releases

### Responsibilities and privileges

The following apply to the part of the codebase for which one would be a maintainer:

* Maintainer status may be a precondition to accepting large code contributions

* Demonstrates sound technical judgement

* Responsible for project quality control via [code reviews](https://github.com/istio/istio/wiki/Reviewing-Pull-Requests)

    * Focus on code quality and correctness, including testing and factoring

    * Focus on holistic acceptance of contribution such as dependencies with other features, backwards / forwards compatibility, API and flag definitions, etc

* Expected to be responsive to review requests as per [community expectations](https://github.com/istio/istio/wiki/Reviewing-Pull-Requests);

* May approve code contributions for acceptance

* Maintainers in an area get a vote when a working group needs to make decisions.

## Triager

Triagers are members that help triage issues. They can set priority, assignment, milestones, and labels.

### Requirements

Triagers are appointed by the <a href="./TECH-OVERSIGHT-COMMITTEE.md">technical oversight committee</a>

### Responsibilities and privileges

The following apply to the area / component for which one would be an owner.

* Perform issue triage on GitHub

* Apply/remove/create/delete GitHub labels and milestones

## Lead

Working group leads, or just ‘leads’, are maintainers of an entire area that have demonstrated good judgement and responsibility.
Leads accept design proposals and approve design decisions for their area of ownership, triage issues, and run regular working group
meetings.

### Requirements

Getting to be a lead of an existing working group:

* Recognized as having expertise in the group’s subject matter

* Maintainer for some part of the codebase for at least 3 months

* Member for at least 1 year

* Primary reviewer for 20 substantial PRs

* Reviewed or merged at least 50 PRs

* Appointed by the <a href="./TECH-OVERSIGHT-COMMITTEE.md">technical oversight committee</a>

Establishing the leads for a new working group:

* Originally authored or contributed major functionality to an area

* A maintainer in the CODEOWNERS file for the group’s code

* Maintainer for some part of the codebase for at least 3 months

* Member for at least 1 year

* Primary reviewer for 20 substantial PRs

* Reviewed or merged at least 50 PRs

* Appointed by the <a href="./TECH-OVERSIGHT-COMMITTEE.md">technical oversight committee</a>

### Responsibilities and privileges

The following apply to the area / component for which one would be an owner.

* Run their working group as outlined in the [Working Group Processes](WORKING-GROUP-PROCESSES.md) document.

* Strive for consensus on technical matters within the working group.

* Design/proposal approval authority over the area / component, though escalation to the <a href="./TECH-OVERSIGHT-COMMITTEE.md">technical oversight committee</a> is possible

* Perform issue triage on GitHub

* Apply/remove/create/delete GitHub labels and milestones

* Expected to work to holistically maintain the health of the project through:

    * Reviewing PRs

    * Fixing bugs

    * Mentoring and guiding maintainers, members, and contributors

## Administrator

Administrators are responsible for the bureaucratic aspects of the project.

### Requirements

* Appointed by the <a href="./TECH-OVERSIGHT-COMMITTEE.md">technical oversight committee</a>

### Responsibilities and privileges

* Manage a variety of infrastructure support for the Istio project as described in [ADMINS-FOR-ISTIO](./ADMINS-FOR-ISTIO.md)

* Although admins may have the authority to override any policy and cut corners, we expect admins to generally abide
by the overall rules of the project. For example, unless strictly necessary, admins should not approve and/or commit
PRs they aren't entitled to if they were not admins.

## Release manager

Individual responsible for a particular release of the product. This person takes ownership of the
release processes and knocks down obstacles in order to drive to a successful timely general availability of
the release.

### Requirements

* Appointed by the <a href="./TECH-OVERSIGHT-COMMITTEE.md">technical oversight committee</a>

### Responsibilities and privileges

* Get a release out the door.

* Admin privilege over the GitHub repos.

## Sponsor

A sponsor is a member that wishes to vouch for another user to support a user being assigned a specific role.

### Requirements

* Sponsors must have close interactions with the user - e.g. code/design/proposal review, coordinating on issues, etc.

* Sponsors are responsible for assessing whether a new potential user behaves in accordance to our <a href="./CONTRIBUTING.md">contribution guidelines</a>.

## Activity and access reviews

Organization administrators and working group leads should review member and maintainer activity every 6 months.
The review uses the existing inactivity thresholds: 180 days for members and over one year for maintainers.
Its purpose is to keep access aligned with current responsibilities and reduce the risk from dormant accounts,
not to impose contribution quotas or penalize responsible AI use.

* Activity reports or automated checks may identify accounts for review, but must not remove access automatically.
Reviewers must consider substantive work across Istio repositories and working groups, including reviews, documentation,
mentoring, release work, and participation that may not be visible in GitHub activity.

* Before proposing removal of membership or a transition to emeritus maintainer, contact the individual and their relevant
working group leads or sponsor. Give the individual at least 30 days to respond, describe ongoing contributions,
or explain a planned absence. Do not change access for inactivity until that response period has ended and a human review
is complete. A lack of public GitHub activity alone is not sufficient to conclude that someone is inactive.

* Administrators and relevant working group leads should review responses and record the outcome and rationale in the PR
that updates access, or in the review record if access is retained. Document any agreed exception and when it will be reviewed
again, without publishing private details about an absence.

* For confirmed inactive members, administrators should remove organization membership and associated access.
For confirmed inactive maintainers, working group leads and administrators should coordinate the transition to emeritus,
including removal of approval access if applies and applicable team configuration and an update to
[`org/emeritus.yaml`](org/emeritus.yaml). Preserve emeritus voting rights as described in the maintainer requirements.

* Former members and emeritus maintainers are welcome to return through the normal membership or maintainer process,
with sponsorship and evidence of renewed engagement.
