Here is a high-level roadmap for Phoenix to give contributors some idea of what areas are most in need of contributions. When you start working on (part of) one of these goals, please do create a GitHub issue for it and optionally mention that issue here.

This roadmap uses the following terminology:

* Visitor: someone who visits Phoenix but is not signed in
* Contributor: someone who is signed in
* Curator: signed-in team member

So, without further ado, the milestones in order of importance:

# Minimal features needed for the team to use Phoenix for reviewing ToS's

Phoenix *cannot* be used for reviewing terms of service unless it's possible to:

- [X] Add a service as a curator
- [x] Add a case as a curator
- [X] Add a point (=linking a case to a service) as a curator
- [X] Update a service as a curator
- [x] Update a case as a curator
- [x] Update a point as a curator

# Minimal features needed for drive-by contributors to use Phoenix for reviewing ToS's

Phoenix *cannot* be opened to the general public for reviewing terms of service unless it's possible to:

- [X] Sign up for a contributor account as a visitor
- [x] Suggest a point (=linking a case to a service) as a contributor
- [x] Approve/reject suggested points as a curator
- [x] Suggest a case as a contributor (?)
- [x] Approve/reject suggested cases as a curator
- [ ] Suggest a service as a contributor ([#387](https://github.com/tosdr/phoenix/issues/387))
- [ ] Approve/reject suggested services as a curator
- [ ] See consistent ratings between the current tosdr.org and the Phoenix data as a visitor

# Minimal features needed for Phoenix to manage the display of ratings on tosdr.org

Phoenix *cannot* be used to display ratings on tosdr.org unless it's possible to:

- [X] View grades of services as a visitor
- [X] View points associated with services as a visitor
- [ ] Practically never encounter downtime as a visitor

# Other things we'd like to do

Phoenix is already useful without these, but it would be nicer to use it if it's possible to:

- [x] Create topics as a curator
- [x] Link cases to topics as a curator
- [x] Mark points as "featured" as a curator
- [ ] Add comments on why a suggested case was approved/rejected (especially the latter)
- [ ] Suggest points as "not/no longer relevant" as a contributor
- [ ] Approve "not/no longer relevant" suggestions as a curator
- [ ] Link points to the relevant tosback data as a contributor
- [ ] Automatically have points show up on tosdr.org and in the API, without having to manually run an export script as a curator

(This roadmap originated in [#381](https://github.com/tosdr/phoenix/issues/381).)