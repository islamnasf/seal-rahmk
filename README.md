# Seal Rahmk — Social API

REST API for a social app: posts shared with friends or family, comments, likes, plus a small content library of hadith, azkar and doaa with search. Laravel 8 with JWT authentication.

## Features

- JWT authentication: register, login, profile, logout (`tymon/jwt-auth`).
- Posts: general feed, friend posts, family posts; create, edit, delete.
- Comments on posts.
- Like / unlike a post.
- Friends and families (groups), with their own post feeds.
- Content library: hadith, azkar and doaa.
- Search across the content.

## Tech stack

- PHP 7.3+ / 8.0, Laravel 8
- MySQL (see `.env.example`)
- JWT authentication with `tymon/jwt-auth`
- API resources for the JSON responses

## Main models

`Post`, `FriendPost`, `FamilyPost`, `Comment`, `Like`, `Friend`, `Family`, `Hadith`, `Azkar`, `Doaa`, `User`

## Getting started

```bash
composer install
cp .env.example .env
php artisan key:generate
# set the DB_* values in .env
php artisan migrate
php artisan serve
```

Authenticate with `POST /api/auth/login`, then send the token as `Authorization: Bearer <token>`.

## Main endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/auth/register`, `/api/auth/login` | Create an account / get a token |
| GET | `/api/auth/profile` | Current user |
| GET/POST/PUT/DELETE | `/api/post`, `/api/post_friend`, `/api/post_family` | Posts |
| POST/DELETE | `/api/comment` | Comments |
| POST | `/api/like_unlike_post/{post_id}` | Like or unlike a post |
| POST | `/api/friend`, `/api/family` | Friends and families |
