# StudyFlow Milestone 3 — Risk Register

**Project:** StudyFlow
**Milestone:** 3 — Deployment, CI/CD, and Final Release
**Last Updated:** November 29, 2026
**Owner:** StudyFlow Development Team

## 1. Purpose

This risk register identifies technical and operational risks that may affect StudyFlow's deployment, reliability, security, and final release. It records observed issues, mitigation actions, remaining work, and current risk status.

Likelihood and impact are assessed qualitatively as Low, Medium, or High. Risk status reflects the project's progress as of November 29, 2026.

## 2. Risk Register

| ID | Risk | Likelihood | Impact | Mitigation / Response | Status |
|---|---|---|---|---|---|
| R-01 | Render free PostgreSQL expiration may make the deployed application unavailable. | High | High | The free database is scheduled to expire on December 25, 2026. Complete the final demonstration before expiration and plan for database renewal or migration if continued hosting is required. | Open |
| R-02 | Database data may be lost if backups are unavailable or cannot be restored. | Medium | High | Created a PostgreSQL custom-format backup using `pg_dump` and successfully restored it to an isolated PostgreSQL 18.7 Docker database. Verified the restored tables, constraints, and record counts. Continue taking secure backups and periodically testing restoration. | Mitigated / Monitoring |
| R-03 | Deployment may fail or publish code that has not passed automated checks. | Medium | High | GitHub Actions triggers Render deployments only after successful CI on `main`. On November 29, 2026, the CD workflow successfully triggered both Render services. The backend and frontend reached Live status using commit `430b944`. Post-deployment health, login, and Dashboard checks passed. Continue monitoring future deployments. | Mitigated / Monitoring |
| R-04 | Changes may be merged without required CI results or independent review. | Medium | High | GitHub Branch Protection requires Pull Requests, successful Backend Tests and Frontend Build checks, and one reviewer approval before merging into `main`. PR #74 verified that a deliberately failing required check blocks merging. Subsequent approved Pull Requests with passing checks were successfully merged. | Mitigated / Monitoring |
| R-05 | Vulnerabilities in development dependencies may affect local development or future builds. | Medium | Medium | Review npm audit reports, avoid unnecessary breaking upgrades, and track dependency updates. On November 28, both frontend and backend production-dependency audits reported zero known vulnerabilities, while development-dependency findings remained. | Monitoring |
| R-06 | Incorrect environment variables, CORS settings, or API URLs may prevent frontend–backend communication. | Medium | High | Store secrets in Render and GitHub settings, configure the production API URL, and validate registration, login, course management, and task management through the public site. | Mitigated |
| R-07 | Client-side routes may return Not Found when accessed directly. | Medium | Medium | Configure the Render Static Site rewrite rule from `/*` to `/index.html`. Verify that direct access to protected routes redirects unauthenticated users to login. | Mitigated |
| R-08 | Differences between local and hosted environments may cause inconsistent behavior. | Medium | Medium | Maintain Docker Compose setup instructions, run automated CI checks, document Windows setup procedures, and perform end-to-end checks on the hosted application. | Mitigated / Monitoring |
| R-09 | Exposed credentials or deployment hooks could allow unauthorized access or deployment. | Low | High | Store database credentials, JWT secrets, and Render deploy hooks in environment settings or GitHub Actions secrets. Do not commit or share secret values. Rotate credentials if exposure is suspected. | Monitoring |

## 3. Verification Evidence

The following activities were completed during Milestone 3:

- Deployed PostgreSQL, the Express backend, and the React frontend to Render.
- Applied all four database migrations and verified the resulting database schema.
- Confirmed that the public backend health endpoint responds successfully.
- Verified registration, login, and JWT issuance through the deployed backend.
- Verified frontend login and protected Dashboard access.
- Created Course and Academic Task records through the public application.
- Confirmed that application data persisted after logout and login.
- Verified task updates, automatic progress normalization on completion, and Dashboard statistics.
- Successfully deleted test Course and Task records.
- Verified that frontend and backend production-dependency audits returned zero known vulnerabilities.
- Created a GitHub Actions CD workflow and opened a Pull Request for review.
- Created a production PostgreSQL backup on November 28, 2026, using `pg_dump`.
- Verified the backup archive using `pg_restore --list`.
- Successfully restored the backup to an isolated PostgreSQL 18.7 Docker database.
- Confirmed that the restored database contained all three application tables and that record counts matched the expected test data: 1 user, 0 courses, and 0 academic tasks.
- Removed the temporary restore container after verification while retaining the original backup file outside the Git repository.
- On November 29, 2026, verified the GitHub Actions CD workflow successfully triggered both Render deployment hooks after successful CI on `main`.
- Confirmed that the production backend and frontend reached Live status using the same commit (`430b944`) from `main`.
- Verified the deployed backend health endpoint, frontend login, and authenticated Dashboard after automated deployment.
- Configured GitHub Branch Protection to require Pull Requests and successful Backend Tests and Frontend Build checks before merging into `main`.
- Verified merge blocking through PR #74: Backend Tests passed, Frontend Build failed due to an intentionally introduced ESLint error, and GitHub disabled the Merge button.
- Closed PR #74 without merging and deleted the temporary test branches.

These checks demonstrate that the core hosted application is operational, the database backup can be restored successfully, the automated CD pipeline deploys the application, and required CI checks prevent merging failing changes into `main`. GitHub Branch Protection also requires one reviewer approval, and approved Pull Requests with passing required checks have been successfully merged.

## 4. Final Release Status and Remaining Maintenance Actions

The following Milestone 3 release activities were completed on November 29, 2026:

1. Configured GitHub Branch Protection with required CI checks and one reviewer approval.
2. Verified CI merge-blocking enforcement through PR #74.
3. Verified that approved Pull Requests with passing CI checks can be merged.
4. Completed final regression and deployment verification of the public application.
5. Published the `milestone-3` and v1.0 Git tags at commit `44d0015`.
6. Published the GitHub v1.0 Release.
7. Updated the README and Windows TA Verification Guide with final deployment and release information.

The following maintenance actions remain relevant after the release:

1. Renew or migrate the Render PostgreSQL database before its scheduled expiration on December 25, 2026, if continued hosting is required.
2. Preserve the verified database backup, take future secure backups, and periodically test restoration.
3. Monitor development-dependency vulnerabilities and apply appropriate updates.
4. Monitor future CI/CD executions and deployed application health.
5. Review this risk register whenever deployment configuration, dependencies, or operational conditions change.

## 5. Maintenance and Review

The team will review this register when deployment settings change, new vulnerabilities are identified, a major defect occurs, or a release decision is made.

Each unresolved risk should remain visible in the project documentation until its mitigation has been implemented and verified. Risks should not be marked as resolved solely because a proposed solution has been documented.
