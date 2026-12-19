<p align="center">
  <img src="https://raw.githubusercontent.com/fleetling/.github/main/profile/fleet.svg" width="360" alt="Three blue ships carrying servers">
</p>

<h1 align="center">From pet project to production fleet</h1>

We're building **Fleetling**, a self-hosted cloud platform for people who want to run apps on their own servers. Our goal is to make running a database, connecting machines and keeping them up to date as straightforward as using a managed service.

Imagine starting a small web app on a single VPS. Your app, PostgreSQL and a background worker share the server you already pay for. When traffic picks up, you can add a second server for more copies of the app while keeping the database where it is.

### What works in the lab

Our prototype installs a Kubernetes cluster, starts PostgreSQL and a message queue, and adds a worker node. One of our tests writes a guestbook entry, shuts down the cluster and checks that the entry is still there after a cold start.

Fleetling is an **early prototype**. We’re still testing upgrades and recovery before recommending it for production.
