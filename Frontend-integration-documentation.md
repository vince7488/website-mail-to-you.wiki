All examples below use:

```text
https://forms.example.com/v1/forms/contact
```

## Plain HTML—no JavaScript required

```html
<form
  method="post"
  action="https://forms.example.com/v1/forms/contact"
  accept-charset="UTF-8"
>
  <div>
    <label for="contact-name">Name</label>
    <input
      id="contact-name"
      name="name"
      type="text"
      minlength="2"
      maxlength="120"
      autocomplete="name"
      required
    >
  </div>

  <div>
    <label for="contact-email">Email</label>
    <input
      id="contact-email"
      name="email"
      type="email"
      maxlength="254"
      autocomplete="email"
      required
    >
  </div>

  <div>
    <label for="contact-topic">Topic</label>
    <input
      id="contact-topic"
      name="topic"
      type="text"
      maxlength="100"
    >
  </div>

  <div>
    <label for="contact-message">Message</label>
    <textarea
      id="contact-message"
      name="message"
      minlength="10"
      maxlength="5000"
      required
    ></textarea>
  </div>

  <div class="form-honeypot" aria-hidden="true">
    <label for="company-website">Company website</label>
    <input
      id="company-website"
      name="company_website"
      type="text"
      tabindex="-1"
      autocomplete="off"
    >
  </div>

  <button type="submit">Send message</button>
</form>
```

```css
.form-honeypot {
  position: absolute;
  left: -10000px;
  width: 1px;
  height: 1px;
  overflow: hidden;
}
```

The backend recognizes `application/x-www-form-urlencoded` and returns a `303 See Other` redirect to the configured success or error page.

Limitations:

- Backend validation errors cannot be displayed inline without JavaScript.
- The timing field is unavailable.
- Browser-native validation still provides a reasonable, accessible baseline.

## Vanilla JavaScript

```html
<form id="contact-form">
  <!-- Use the same labeled fields as the plain HTML example. -->
</form>

<p id="contact-status" role="status" aria-live="polite"></p>

<script type="module">
  const endpoint =
    "https://forms.example.com/v1/forms/contact";

  const form = document.querySelector("#contact-form");
  const status = document.querySelector("#contact-status");
  const startedAt = Math.floor(Date.now() / 1000);

  form.addEventListener("submit", async (event) => {
    event.preventDefault();

    const submitButton = form.querySelector('[type="submit"]');
    const formData = new FormData(form);

    const payload = {
      name: String(formData.get("name") ?? ""),
      email: String(formData.get("email") ?? ""),
      topic: String(formData.get("topic") ?? ""),
      message: String(formData.get("message") ?? ""),
      company_website: String(
        formData.get("company_website") ?? ""
      ),
      _started_at: startedAt,
    };

    submitButton.disabled = true;
    status.textContent = "Sending…";

    try {
      const response = await fetch(endpoint, {
        method: "POST",
        mode: "cors",
        credentials: "omit",
        headers: {
          "Content-Type": "application/json",
          "Accept": "application/json",
        },
        body: JSON.stringify(payload),
      });

      const result = await response.json();

      if (!response.ok) {
        throw new Error(
          result.message ?? "The message could not be sent."
        );
      }

      form.reset();
      status.textContent = "Your message was sent.";
    } catch (error) {
      status.textContent =
        error instanceof Error
          ? error.message
          : "The message could not be sent.";
    } finally {
      submitButton.disabled = false;
    }
  });
</script>
```

## React

```tsx
import { FormEvent, useRef, useState } from "react";

const endpoint =
  "https://forms.example.com/v1/forms/contact";

export function ContactForm() {
  const startedAt = useRef(Math.floor(Date.now() / 1000));
  const [status, setStatus] =
    useState<"idle" | "sending" | "sent" | "error">("idle");
  const [message, setMessage] = useState("");

  async function handleSubmit(
    event: FormEvent<HTMLFormElement>,
  ) {
    event.preventDefault();

    const form = event.currentTarget;
    const data = new FormData(form);

    setStatus("sending");
    setMessage("Sending…");

    try {
      const response = await fetch(endpoint, {
        method: "POST",
        mode: "cors",
        credentials: "omit",
        headers: {
          "Content-Type": "application/json",
          "Accept": "application/json",
        },
        body: JSON.stringify({
          name: data.get("name"),
          email: data.get("email"),
          topic: data.get("topic"),
          message: data.get("message"),
          company_website: data.get("company_website"),
          _started_at: startedAt.current,
        }),
      });

      const result = await response.json();

      if (!response.ok) {
        throw new Error(result.message);
      }

      form.reset();
      setStatus("sent");
      setMessage("Your message was sent.");
    } catch (error) {
      setStatus("error");
      setMessage(
        error instanceof Error
          ? error.message
          : "The message could not be sent.",
      );
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      {/* Add properly labeled name, email, topic,
          message, and honeypot fields here. */}

      <button type="submit" disabled={status === "sending"}>
        Send message
      </button>

      <p role="status" aria-live="polite">
        {message}
      </p>
    </form>
  );
}
```

## Vue

```vue
<script setup lang="ts">
import { reactive, ref } from "vue";

const endpoint =
  "https://forms.example.com/v1/forms/contact";

const startedAt = Math.floor(Date.now() / 1000);
const sending = ref(false);
const status = ref("");

const form = reactive({
  name: "",
  email: "",
  topic: "",
  message: "",
  company_website: "",
});

async function submit() {
  sending.value = true;
  status.value = "Sending…";

  try {
    const response = await fetch(endpoint, {
      method: "POST",
      mode: "cors",
      credentials: "omit",
      headers: {
        "Content-Type": "application/json",
        "Accept": "application/json",
      },
      body: JSON.stringify({
        ...form,
        _started_at: startedAt,
      }),
    });

    const result = await response.json();

    if (!response.ok) {
      throw new Error(result.message);
    }

    form.name = "";
    form.email = "";
    form.topic = "";
    form.message = "";
    status.value = "Your message was sent.";
  } catch (error) {
    status.value =
      error instanceof Error
        ? error.message
        : "The message could not be sent.";
  } finally {
    sending.value = false;
  }
}
</script>

<template>
  <form @submit.prevent="submit">
    <!-- Add labeled fields using v-model. -->

    <button type="submit" :disabled="sending">
      Send message
    </button>

    <p role="status" aria-live="polite">
      {{ status }}
    </p>
  </form>
</template>
```

## Angular

Create a small injectable form service rather than placing transport logic throughout components. Angular’s `HttpClient.post()` serializes plain objects as JSON and sends only after its returned Observable is subscribed. [Angular HTTP guide](https://angular.dev/guide/http/making-requests)

```ts
import { Injectable, inject } from "@angular/core";
import { HttpClient } from "@angular/common/http";

export interface ContactSubmission {
  name: string;
  email: string;
  topic: string;
  message: string;
  company_website: string;
  _started_at: number;
}

export interface FormResponse {
  ok: boolean;
  requestId: string;
  message: string;
}

@Injectable({ providedIn: "root" })
export class ContactFormService {
  private readonly http = inject(HttpClient);

  submit(submission: ContactSubmission) {
    return this.http.post<FormResponse>(
      "https://forms.example.com/v1/forms/contact",
      submission,
    );
  }
}
```

Component:

```ts
import { Component, inject } from "@angular/core";
import {
  FormBuilder,
  ReactiveFormsModule,
  Validators,
} from "@angular/forms";
import { ContactFormService } from "./contact-form.service";

@Component({
  selector: "app-contact-form",
  standalone: true,
  imports: [ReactiveFormsModule],
  templateUrl: "./contact-form.component.html",
})
export class ContactFormComponent {
  private readonly builder = inject(FormBuilder);
  private readonly forms = inject(ContactFormService);
  private readonly startedAt = Math.floor(Date.now() / 1000);

  sending = false;
  status = "";

  form = this.builder.nonNullable.group({
    name: ["", [Validators.required, Validators.maxLength(120)]],
    email: ["", [Validators.required, Validators.email]],
    topic: ["", [Validators.maxLength(100)]],
    message: ["", [Validators.required, Validators.maxLength(5000)]],
    company_website: [""],
  });

  submit() {
    if (this.form.invalid || this.sending) {
      this.form.markAllAsTouched();
      return;
    }

    this.sending = true;
    this.status = "Sending…";

    this.forms
      .submit({
        ...this.form.getRawValue(),
        _started_at: this.startedAt,
      })
      .subscribe({
        next: () => {
          this.form.reset();
          this.status = "Your message was sent.";
          this.sending = false;
        },
        error: () => {
          this.status = "The message could not be sent.";
          this.sending = false;
        },
      });
  }
}
```

Configure `HttpClient` according to the Angular version, using `provideHttpClient()` where required.

### Static Next.js

Keep the page as a Server Component and isolate the interactive form in a small Client Component.

Public build-time configuration:

```dotenv
NEXT_PUBLIC_FORM_ENDPOINT=https://forms.example.com/v1/forms/contact
```

This endpoint is intentionally public. Never place SMTP credentials in a `NEXT_PUBLIC_` value.

```tsx
"use client";

import { FormEvent, useRef, useState } from "react";

const endpoint = process.env.NEXT_PUBLIC_FORM_ENDPOINT;

export function ContactForm() {
  const startedAt = useRef(Math.floor(Date.now() / 1000));
  const [status, setStatus] = useState("");

  async function submit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();

    if (!endpoint) {
      setStatus("The contact form is unavailable.");
      return;
    }

    const form = event.currentTarget;
    const data = new FormData(form);

    setStatus("Sending…");

    try {
      const response = await fetch(endpoint, {
        method: "POST",
        credentials: "omit",
        headers: {
          "Content-Type": "application/json",
          "Accept": "application/json",
        },
        body: JSON.stringify({
          name: data.get("name"),
          email: data.get("email"),
          topic: data.get("topic"),
          message: data.get("message"),
          company_website: data.get("company_website"),
          _started_at: startedAt.current,
        }),
      });

      const result = await response.json();

      if (!response.ok) {
        throw new Error(result.message);
      }

      form.reset();
      setStatus("Your message was sent.");
    } catch (error) {
      setStatus(
        error instanceof Error
          ? error.message
          : "The message could not be sent.",
      );
    }
  }

  return (
    <form onSubmit={submit}>
      {/* Accessible fields go here. */}

      <button type="submit">Send message</button>

      <p role="status" aria-live="polite">
        {status}
      </p>
    </form>
  );
}
```

No Next.js API route, Route Handler, Server Action, or Node.js runtime is required. This remains compatible with `output: "export"`.

## ASP.NET

For Razor Pages or MVC views, the native HTML example can be used directly. The browser posts to the PHP endpoint and follows its configured redirect.

For Blazor WebAssembly, use `HttpClient`:

```razor
@using System.ComponentModel.DataAnnotations
@using System.Net.Http.Json
@inject HttpClient Http

<EditForm Model="_form" OnValidSubmit="SubmitAsync">
    <DataAnnotationsValidator />

    <label>
        Name
        <InputText @bind-Value="_form.Name" />
    </label>

    <label>
        Email
        <InputText @bind-Value="_form.Email" />
    </label>

    <label>
        Message
        <InputTextArea @bind-Value="_form.Message" />
    </label>

    <button type="submit" disabled="@_sending">
        Send message
    </button>

    <p role="status" aria-live="polite">@_status</p>
</EditForm>

@code {
    private readonly ContactModel _form = new();
    private readonly long _startedAt =
        DateTimeOffset.UtcNow.ToUnixTimeSeconds();

    private bool _sending;
    private string _status = "";

    private async Task SubmitAsync()
    {
        _sending = true;
        _status = "Sending…";

        var response = await Http.PostAsJsonAsync(
            "https://forms.example.com/v1/forms/contact",
            new
            {
                name = _form.Name,
                email = _form.Email,
                topic = "",
                message = _form.Message,
                company_website = "",
                _started_at = _startedAt
            }
        );

        _status = response.IsSuccessStatusCode
            ? "Your message was sent."
            : "The message could not be sent.";

        _sending = false;
    }

    private sealed class ContactModel
    {
        [Required, StringLength(120)]
        public string Name { get; set; } = "";

        [Required, EmailAddress]
        public string Email { get; set; } = "";

        [Required, StringLength(5000, MinimumLength = 10)]
        public string Message { get; set; } = "";
    }
}
```

`PostAsJsonAsync()` is the standard .NET helper for serializing and sending a JSON `POST`. [Microsoft HttpClient documentation](https://learn.microsoft.com/en-us/dotnet/framework/network-programming/requesting-data)

This example is specifically browser-side Blazor WebAssembly. A server-side ASP.NET service should eventually use an authenticated server-to-server client rather than depending on browser-origin checks.

### cURL

Health check:

```bash
curl --fail-with-body \
  https://forms.example.com/health
```

CORS preflight:

```bash
curl -i \
  -X OPTIONS \
  -H 'Origin: https://www.example.com' \
  -H 'Access-Control-Request-Method: POST' \
  -H 'Access-Control-Request-Headers: content-type' \
  https://forms.example.com/v1/forms/contact
```

JSON submission:

```bash
curl --fail-with-body \
  -X POST \
  -H 'Origin: https://www.example.com' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  --data '{
    "name": "Jane Example",
    "email": "jane@example.net",
    "topic": "Test submission",
    "message": "This is a test message from cURL.",
    "company_website": "",
    "_started_at": 1791510123
  }' \
  https://forms.example.com/v1/forms/contact
```

Form-encoded submission:

```bash
curl -i \
  -X POST \
  -H 'Origin: https://www.example.com' \
  --data-urlencode 'name=Jane Example' \
  --data-urlencode 'email=jane@example.net' \
  --data-urlencode 'topic=Test submission' \
  --data-urlencode 'message=This is a form-encoded test.' \
  --data-urlencode 'company_website=' \
  https://forms.example.com/v1/forms/contact
```

The manually supplied `Origin` is for testing—it is not authentication.