# ✈️ TravelGenie

**An AI travel planning assistant.** Create a trip, chat with TravelGenie about where to go and what to do, check the weather, and save the ideas you love to your trip.

Built with Ruby on Rails, Hotwire and [RubyLLM](https://rubyllm.com).

---

## Features

- **Accounts:** sign up, log in and reset passwords with Devise.
- **Trips:** a name, destination, dates and an optional cover image.
- **Chats:** several conversations per trip, each titled automatically from your first message.
- **AI assistant:** knows the trip's destination and dates, remembers the conversation, and replies in formatted Markdown.
- **Save from chat:** ask TravelGenie to save a suggestion and it adds it to the trip.
- **Weather:** current conditions, or a daily forecast for dates up to about two weeks ahead.
- **Trip items:** add, edit and delete them yourself, and tag them *Accommodations*, *Food*, *Activities* or *Things to pack*.

## Tech stack

| Area | Tools |
|---|---|
| Language and framework | Ruby 3.3.5, Rails 8.1 |
| Database | PostgreSQL |
| Front end | ERB, Turbo, Stimulus, import maps, Bootstrap 5, Font Awesome, Simple Form |
| AI | RubyLLM 1.2 with OpenAI `gpt-4.1-mini` |
| Weather | [Open-Meteo](https://open-meteo.com) geocoding and forecast APIs (no key needed) |
| Authentication | Devise |
| Images | Active Storage with Cloudinary in development |
| Markdown | Kramdown (GFM) with Rouge highlighting |
| Tags | acts-as-taggable-on |
| Jobs, cache, cable | Solid Queue, Solid Cache, Solid Cable |

## How a message works

```mermaid
sequenceDiagram
    actor User
    participant App as MessagesController
    participant LLM as RubyLLM (OpenAI)
    participant Tools
    User->>App: Send a message
    App->>App: Save it, rebuild the chat history
    App->>LLM: Instructions, trip context, history, message
    opt Needs weather or is asked to save
        LLM->>Tools: WeatherTool or TripItemsTool
        Tools-->>LLM: Result
    end
    LLM-->>App: Reply
    App->>App: Save reply, create a title if needed
    App-->>User: Turbo Stream adds both messages
```

The instructions given to the assistant live in `SYSTEM_PROMPT` in `app/controllers/messages_controller.rb`. It only saves items when the latest message explicitly asks it to.

### The two tools

| Tool | File | What it does |
|---|---|---|
| `TripItemsTool` | `app/tools/trip_items_tool.rb` | Creates a trip item, with a name and optional notes, on the current trip |
| `WeatherTool` | `app/tools/weather_tool.rb` | Finds the city's coordinates, then fetches current or daily weather |

Chat titles are generated separately in `app/models/chat.rb`.

## Data model

```mermaid
erDiagram
    USER ||--o{ TRIP : plans
    USER ||--o{ CHAT : owns
    TRIP ||--o{ CHAT : has
    TRIP ||--o{ TRIP_ITEM : saves
    CHAT ||--o{ MESSAGE : contains

    USER {
        string email
    }
    TRIP {
        string name
        string destination
        date start_date
        date end_date
    }
    CHAT {
        string title
    }
    MESSAGE {
        string role
        text content
    }
    TRIP_ITEM {
        string name
        text notes
    }
```

Trips also have one attached image, and trip items can have tags.

## Main routes

| Path | Purpose |
|---|---|
| `/` | Landing page (public; everything else needs a login) |
| `/trips` | Your trips |
| `/trips/:id` | A trip with its chats and saved items |
| `/trips/:trip_id/chats` (POST) | Start a chat |
| `/chats/:id` | A conversation |
| `/chats/:chat_id/messages` (POST) | Send a message |
| `/trips/:trip_id/trip_items/new` | Add an item |
| `/trip_items/:id/edit` | Edit an item |

## Project structure

```
app/
├── controllers/   trips, chats, messages, trip items, pages
├── models/        User, Trip, Chat, Message, TripItem
├── tools/         AI tools (weather, saving items)
├── views/         ERB templates and Turbo Streams
└── assets/        SCSS and images
config/            routes, RubyLLM setup, environments
db/                schema, migrations, seeds
```

## Roadmap ideas

- Write model, controller and tool tests.
- Harden access control and input handling.
- Show a loading state, or stream replies, while the assistant is thinking.
- Move AI calls into a background job.
- Improve weather lookups and error messages.
- Tidy up unused files and code.

## Contributors

- [@ceronediana](https://github.com/ceronediana)
- [@Lila-EV](https://github.com/Lila-EV)
- [@jessames](https://github.com/jessames)

---

Started from the [Le Wagon Rails templates](https://github.com/lewagon/rails-templates).

---

## 🌍 [Visit the app here!](https://ai-travel-assistant-a1cea809ab6d.herokuapp.com/)
