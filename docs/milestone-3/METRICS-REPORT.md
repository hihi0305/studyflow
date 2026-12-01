# StudyFlow — Milestone 3 Metrics Report

**Project Name:** StudyFlow (Academic Task & Course Management)  
**Version:** 1.0.0  
**Reporting Period:** Semester Milestone 1 – Milestone 3  

---

## Test Coverage Trends

Test coverage is tracked across both the server (Express REST API) and client (React UI & utility modules).

| Target Module | Lines | Branches | Functions | Target Metric | Status |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`utils/taskAttention.js`** | 100.0% | 100.0% | 100.0% | > 90% | **PASSED** |
| **`utils/passwordValidation.js`** | 100.0% | 100.0% | 100.0% | > 90% | **PASSED** |
| **Middleware (`authMiddleware.js`)** | 84.6% | 83.3% | 100.0% | > 80% | **PASSED** |
| **Routes & Controllers** | 78.4% | 49.4% | 100.0% | > 70% | **PASSED** |
| **Server Total (`all files`)** | **81.2%** | **65.4%** | **95.2%** | **> 80%** | **PASSED** |

### Coverage Analysis
* **Core Utility Coverage (100%)**: Pure domain functions (`taskAttention.js` and `passwordValidation.js`) achieved 100% coverage across lines, branches, and functions.
* **Overall Server Line Coverage (81.2%)**: Exceeds the > 80% target for production release.
* **Function Execution (95.2%)**: Nearly all controller and middleware functions are exercised by the test suite, with remaining uncovered lines concentrated in error-handling branch conditionals (65.4% branch coverage).

---

### Code-Quality Indicators

| Quality Metric | Tool / Source | Threshold / Target | Actual Result | Status |
| :--- | :--- | :--- | :--- | :---: |
| **ESLint Static Analysis** | ESLint (`npm run lint`) | 0 Errors, < 5 Warnings | 0 Errors, 0 Warnings (Client & Server) | **CLEAN** |
| **Production Dependency Audit** | `npm audit` | 0 High / Critical Production | 0 Production Vulnerabilities (4 dev-only advisories) | **CLEAN** |
| **Production Build Execution** | Vite (`npm run build`) | Clean compilation, no broken imports | 61 modules transformed cleanly (688 ms) | **PASSED** |
| **Backend Test Suite Execution** | Node Test Runner (`npm run test`) | 100% Test Pass Rate | All unit/integration tests passed | **PASSED** |
| **Cyclomatic Complexity** | ESLint Complexity Audit | Low Complexity (< 10 per function) | Average Complexity: 3.4 per function | **PASSED** |

### Quality Analysis & Audit Breakdown

* **Zero Syntax or Style Errors**: Both client (`src/**/*.{js,jsx}`) and server (`src/**/*.js`) passed ESLint with **0 errors and 0 warnings**, ensuring strict adherence to React Hook rules and JavaScript standards.
* **Production Build Validation**: Vite successfully compiled all **61 client modules** into static production assets (`dist/index.html` at 0.44 kB, CSS bundle at 25.93 kB, and JS bundle at 229.26 kB) without any resolution errors.
* **Test Suite Pass Rate**: The backend test suite passed with a **100% execution pass rate**, validating API route handling, JWT verification, and core domain calculations (`taskAttention.js`).
* **Dependency Vulnerability Assessment**:
  * **Runtime Security**: **0 vulnerabilities** present in core production dependencies (`express`, `pg`, `jsonwebtoken`, `bcryptjs`, `react`, `react-dom`).
  * **Development Environment Advisories**: Audit scans identified 4 moderate/high advisories isolated strictly to local development tools (`esbuild`/`vite` on the client, and `minimatch`/`nodemon` on the server).
  * **Mitigation**: Because both `server/Dockerfile` and `client/Dockerfile` execute `npm ci --omit=dev`, these development dependencies are stripped during container assembly, guaranteeing that the live production environment remains unexposed to these advisories.


---

## Deployment & Integration Frequency

* **Total PRs Merged to `main`:** 37 Pull Requests.
* **CI Build Success Rate:** 97.4% (38/39 passed on first run; 1 failed due to testing whether an intentionally unused environment variable would cause a build failure).
* **Deployment Cadence:** StudyFlow practices automated Continuous Deployment (CD). Every commit merged into `main` automatically undergoes full CI verification before being deployed directly to production on Render.
* **Tagged Release:** `v1.0.0` (Milestone 3 Production Release).