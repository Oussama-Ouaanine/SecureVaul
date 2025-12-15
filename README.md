# SecureVault

A secure, user-friendly password manager app for Android built with React Native (Expo).

## Features
- Master password authentication (planned)
- Biometric unlock (planned)
- AES-256 encrypted local storage (planned)
- Add, view, edit, and delete password entries
- Copy username/password to clipboard (auto-clears after 60s)
- Category and notes support
- Settings: clear all entries, lock vault
- Modern UI, responsive and accessible

## Tech Stack
- React Native (Expo managed workflow)
- Zustand (state management)
- AsyncStorage (vault storage)
- Expo SecureStore (planned: master key storage)
- Expo Clipboard (clipboard actions)
- Expo Local Authentication (planned: biometrics)
- React Navigation (stack + tabs)
- CryptoJS (planned: encryption)

## Getting Started

1. **Clone the repo:**
	```bash
	git clone https://github.com/Oussama-Ouaanine/SecureVaul.git
	cd SecureVaul
	```
2. **Install dependencies:**
	```bash
	npm install
	```
3. **Start the Expo dev server:**
	```bash
	npm start
	```
4. **Run on Android:**
	- Scan the QR code with Expo Go, or
	- Press `a` in the terminal to open on an Android emulator/device

## Folder Structure
- `App.js` – App entry, navigation container
- `app/navigation/` – Stack and tab navigators
- `app/screens/` – All app screens (Home, Add, Detail, Settings, etc.)
- `app/store/` – Zustand stores for auth and vault
- `lib/` – Crypto and storage helpers
- `hooks/` – Custom hooks (e.g., auto-lock)
- `components/` – Shared UI components

## Roadmap
- [ ] Master password setup and verification
- [ ] Full AES-256 encryption of vault
- [ ] Biometric unlock
- [ ] Password generator modal
- [ ] Password strength/duplicate/age warnings
- [ ] Search and filter
- [ ] Backup/export and import
- [ ] Dark mode

## Security Notes
- Passwords are stored locally and (soon) encrypted
- Clipboard is auto-cleared after 60 seconds
- No passwords are sent over the network

## License
MIT

---

> Built with ❤️ using React Native and Expo
