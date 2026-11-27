# API Keys & API Configuration

This document describes the API configuration visible in the **KeyFinder Admin frontend** repository. It is based on the current frontend source code.

> **Important:** No third-party API keys (for example, Google Maps, Firebase, Supabase, or cloud-storage credentials) were found in the frontend source inspected. The backend is not included in this repository, so backend-only integrations and secrets cannot be identified here.

## 1. Current API connection

The Axios client is configured in `src/network/index.js`:

- Current base URL: `http://127.0.0.1:3000`
- Requests use the `/api` route prefix.
- The client reads the JWT from browser `localStorage` under the key `token`.
- When a token exists, requests include `Authorization: Bearer <token>`.

The base URL is currently hardcoded. It is **not** currently read from a Vite environment variable.

## 2. Recommended environment configuration

For local development and deployment, replace the hardcoded base URL with a Vite environment variable:

```env
# .env.local (local development; do not commit)
VITE_API_BASE_URL=http://127.0.0.1:3000
```

For a deployed frontend, set `VITE_API_BASE_URL` in the hosting provider's environment settings to the deployed backend origin, for example:

```env
VITE_API_BASE_URL=https://your-backend.example.com
```

The example domain is a placeholder. Use the real backend URL for this project.

Suggested Axios configuration:

```js
export const axiosInstance = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
});
```

Vite exposes variables prefixed with `VITE_` to browser code. Therefore, **never put private API secrets in a `VITE_*` variable**. These values are bundled into client-side code and can be viewed by users.

## 3. API routes currently used by the frontend

All routes below are relative to the configured backend base URL.

| Feature | Method | Endpoint |
|---|---:|---|
| Admin login | POST | `/api/auth/login` |
| Validate user and send OTP | POST | `/api/auth/validateUserAndSendOtp` |
| Validate OTP | POST | `/api/auth/validate-otp` |
| Reset password with OTP | POST | `/api/auth/reset-password-otp` |
| Register user/broker | POST | `/api/auth/signup` |
| List users | GET | `/api/users` |
| Delete user | DELETE | `/api/users/:id` |
| List appointments | GET | `/api/appointments` |
| Get status/statistics | GET | `/api/status` |
| List projects | GET | `/api/projects` |
| Create project | POST | `/api/projects` |
| Get project | GET | `/api/projects/:id` |
| Update project | PUT | `/api/projects/:id` |
| Delete project | DELETE | `/api/projects/:id` |
| List properties | POST | `/api/projects/list-properties` |
| Get property | GET | `/api/projects/property/:id` |
| Update property | PUT | `/api/projects/property/:id` |
| Delete property | DELETE | `/api/projects/property/:id` |
| Add property to project | POST | `/api/projects/:id/property` |
| Upload images | POST | `/api/images` (multipart form data) |

The image upload request sends the selected image file(s) and a `type` field (such as `property` or `user`). The storage provider and its credentials are handled by the backend and cannot be determined from this frontend alone.

## 4. Authentication token

After login, the frontend expects the backend response to contain a user and a token. The Axios request interceptor attaches the token as a bearer token.

The login page checks that the returned user role is `admin` before allowing navigation to the admin dashboard.

Current token storage is browser `localStorage`. This is convenient but exposes the token to JavaScript running on the page; for production, consider a secure, HttpOnly, SameSite cookie-based session if the backend supports it.

## 5. Which keys need to be supplied?

### Frontend

At present, the frontend needs the **backend API URL**, not a third-party API key.

Recommended frontend deployment variable:

- `VITE_API_BASE_URL` — public backend API origin; safe to expose as a URL, not a secret.

### Backend

Check the backend repository and its environment/configuration files for any provider credentials. Possible categories to verify (not confirmed to be used by this project):

- Image/file storage credentials for `POST /api/images`
- Email or OTP delivery provider credentials for password recovery
- Database connection string
- JWT signing secret or private key
- Any external property, map, analytics, or other service API credentials

Keep backend secrets in the backend's environment or secret manager. Never commit real credentials to GitHub, and never expose private credentials through frontend `VITE_*` variables.

## 6. Setup checklist

1. Obtain the deployed backend URL from the backend owner/deployment.
2. Configure `VITE_API_BASE_URL` locally and in the frontend hosting environment.
3. Update `src/network/index.js` to use the environment variable (the current source still hardcodes localhost).
4. Confirm the backend allows requests from the frontend origin via CORS.
5. Confirm the backend's JWT, OTP, database, and image-storage secrets are configured on the backend.
6. Test login, protected requests, image upload, and the password-reset flow.

## 7. Secret safety

- Do not commit `.env`, `.env.local`, credentials, tokens, or private keys.
- Use `.env.example` only for variable names and safe placeholder values.
- Rotate any credential that has been committed or exposed.
- Treat all `VITE_*` values as public client-side configuration.
