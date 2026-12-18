# Use cases

## A builder with a product and two side projects
rex builds a product sold to customers, runs a home server and tests local models. Before: one HANDOFF held all three, and the product's rules loaded while rex worked on the home server. After: `projects/shop-kit/repos/shop-kit` holds the product with its own remote and its own CLAUDE.md, while `projects/home-server/` and `projects/model-lanes/` are notes only. A session started in the product repo loads rex and the product; a home session loads rex alone. rex's plans sit in `projects/shop-kit/STATE.md`, outside the product repo, so they never ship to a customer.

## A producer who absorbs a cloned agent
vera made short videos. A second agent, cloned from vera to keep a comic series apart, ran on the same setup for eight weeks. By then four of the five skills they shared had drifted. The fold: the clone's repo became `projects/comics/repos/comics` under vera, the clone's memory entries moved into vera's memory or the project's `DECISIONS.md`, and a link at the old path kept every reader working. vera now has one set of skills and starts the comics in its own session.

## A designer across six products
biscuit styles six products. An architecture file for one of them was imported from biscuit's CLAUDE.md, so it loaded in every session for all six. After: each product's style guide is `DESIGN.md` in that product's repo, which every agent on the product reads. biscuit keeps the craft in playbooks and `brand/`, and each `projects/<name>/CLAUDE.md` points to that product's guide. A home session loads nothing product-specific.

## An agent with one product
ada works on one repo. ada stays in that repo, with no `projects/` folder, until a second product appears.

## Several agents on one product
The product has one owner. Every other agent works in its own clone under its own `projects/<name>/repos/`, on a branch the owner merges. Worktrees of the owner's repo would share saved approvals and auto memory with the owner.
