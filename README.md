# Chat Application with Mistral AI

A modern chat application built with Next.js 15 and powered by Mistral AI's public API. Features a clean, responsive interface with real-time messaging capabilities.

## Features

- 💬 Real-time chat interface with Mistral AI
- 🎨 Beautiful UI with Tailwind CSS
- ⚡ Built with Next.js 15 and TypeScript
- 📱 Responsive design for all devices
- 🔄 Loading indicators and error handling
- 🕐 Message timestamps

## Prerequisites

- Node.js 18+ 
- npm, yarn, pnpm, or bun
- Mistral AI API key

## Setup

1. **Clone and install dependencies:**
   ```bash
   npm install
   ```

2. **Set up environment variables:**
   ```bash
   cp .env.example .env.local
   ```
   
   Edit `.env.local` and add your Mistral AI API key:
   ```env
   MISTRAL_API_KEY=your_mistral_api_key_here
   ```
   
   Get your API key from [Mistral AI Console](https://console.mistral.ai/)

3. **Run the development server:**
   ```bash
   npm run dev
   ```

4. **Open your browser:**
   Navigate to [http://localhost:3000](http://localhost:3000)

## Usage

1. Enter your message in the text area at the bottom
2. Press Enter or click the Send button
3. Wait for Mistral AI to respond
4. Continue the conversation!

## Project Structure

```
├── src/
│   ├── app/
│   │   ├── api/chat/route.ts    # Mistral AI API endpoint
│   │   ├── page.tsx             # Main chat interface
│   │   └── layout.tsx           # App layout
│   └── ...
├── .env.example                 # Environment variables template
└── README.md
```

## API Endpoints

- `POST /api/chat` - Send message to Mistral AI and receive response

## Technologies Used

- **Framework:** Next.js 15 with App Router
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **AI:** Mistral AI API
- **Icons:** Lucide React

## Build and Deploy

```bash
# Build for production
npm run build

# Start production server
npm start
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is open source and available under the MIT License.
