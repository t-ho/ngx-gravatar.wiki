
## Getting started

Import the `GravatarModule` in your root application module `AppModule` or any other module you need to use gravatar directive:

```typescript
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';

import { AppComponent } from './app.component';

import { GravatarModule } from 'ngx-gravatar';

@NgModule({
  declarations: [AppComponent],
  imports: [
    BrowserModule,
    // Import GravatarModule
    GravatarModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule {}
```

## Use in component

After importing the `GravatarModule`, you can use the `ngxGravatar` directive in `img` tags as below:

```html
<img ngxGravatar [email]="'example@mail.com'" />
<img ngxGravatar [md5Hash]="'fbf2b9cfc0a472389f3620e471bdf0e9'" />
<img ngxGravatar [email]="'example@mail.com'" size="30" />
<img ngxGravatar [email]="'example@mail.com'" size="30" src="assets/avatar.jpg" />
<img ngxGravatar [email]="'example@mail.com'" size="30" src="assets/avatar.jpg" [style]="styleObject" />
```

## Input Parameters

| Attribute         | Type      | Required | Default          | Description                                                                                                                                                                                                          |
| ----------------- | --------- | -------- | ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `email`           | _string_  | requried | (_empty string_) | Email associated with Gravatar, either this attribute or `md5Hash` must be set                                                                                                                                       |
| `md5Hash`         | _string_  | requried | (_empty string_) | MD5 hash of email associated with Gravatar, either this attribute or `email` must be set                                                                                                                             |
| `src`             | _string_  | optional |                  | Custom image to use                                                                                                                                                                                                  |
| `preferGravatar`  | _boolean_ | optional | `false`          | If `true`, Gravatar will have higher priority. Otherwise, `src` image will be loaded first.                                                                                                                          |
| `size`            | _number_  | optional | `40`             | Displayed size of the avatar                                                                                                                                                                                         |
| `ratio`           | _number_  | optional | `2`              | The ratio of requested image size to displayed size                                                                                                                                                                  |
| `round`           | _boolean_ | optional | `true`           | Circle avatar                                                                                                                                                                                                        |
| `cornerRadius`    | _number_  | optional | `0`              | Round the corner of square avatar. Only applied when `round` is set to _false_                                                                                                                                       |
| `borderColor`     | _string_  | optional |                  | Specify the color of the border                                                                                                                                                                                      |
| `borderWidth`     | _number_  | optional |                  | Specify the width of the border                                                                                                                                                                                      |
| `style`           | _object_  | optional |                  | Style object that will be applied on the `<img>` tag. NOTE: It will override others attributes.                                                                                                                      |
| `backgroundColor` | _string_  | optional | `transparent`    | Specify the background color                                                                                                                                                                                         |
| `rating`          | _string_  | optional | `g`              | The rating string of [Gravatar](https://en.gravatar.com/site/implement/images). Possible values: `g`, `pg`, `r`, `x`. `rating` type is case-sensitive.                                                               |
| `fallback`        | _string_  | optional | `retro`          | The fallback string of [Gravatar](https://en.gravatar.com/site/implement/images). Possible values: `blank`, `indenticon`, `mp` (or `mm`), `monsterid`, `retro`, `robohash`, `wavatar`. `fallback` is case sensitive. |

## Override Default Configuration

Default configuration options can be set globally by using the .forRoot() method. Note that the input parameters that are passed into an ngx-gravatar element will override any custom global config options that have been set. Please see below for an example of how to override default configurations.

```typescript
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';

import { AppComponent } from './app.component';

import { GravatarModule, GravatarConfig, FALLBACK, RATING } from 'ngx-gravatar';

const gravatarConfig: GravatarConfig = {
  fallback: FALLBACK.robohash,
  rating: RATING.x,
  backgroundColor: 'rgba(0, 0, 0, 0.1)',
  borderColor: 'rgba(0, 0, 0, 0.1)',
  hasBorder: true // Set this flag to true to have a border by default
};

@NgModule({
  declarations: [AppComponent],
  imports: [
    BrowserModule,
    // Import GravatarModule with custom configuration globally
    GravatarModule.forRoot(gravatarConfig)
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule {}
```

### Options

| Option            | Type      | Required | Default       | Description                                                                                                                                                                                                                |
| ----------------- | --------- | -------- | ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `hasBorder`       | _boolean_ | optional | `false`       | Specify whether to have border or not                                                                                                                                                                                      |
| `preferGravatar`  | _boolean_ | optional | `false`       | If `true`, Gravatar will have higher priority. Otherwise, `src` image will be loaded first.                                                                                                                                |
| `size`            | _number_  | optional | `40`          | Displayed size of the avatar                                                                                                                                                                                               |
| `ratio`           | _number_  | optional | `2`           | The ratio of requested image size to displayed size                                                                                                                                                                        |
| `round`           | _boolean_ | optional | `true`        | Circle avatar                                                                                                                                                                                                              |
| `cornerRadius`    | _number_  | optional | `0`           | Round the corner of square avatar. Only applied when `round` is set to _false_                                                                                                                                             |
| `borderRadius`    | _string_  | optional | `50%`         | Only applied when `round` is set to _true_.                                                                                                                                                                                |
| `borderColor`     | _string_  | optional | `#000000`     | Specify the color of the border                                                                                                                                                                                            |
| `borderWidth`     | _number_  | optional | `1`           | Specify the width of the border                                                                                                                                                                                            |
| `borderStyle`     | _string_  | optional | `solid`       | Specify the style of the border                                                                                                                                                                                            |
| `backgroundColor` | _string_  | optional | `transparent` | Specify the background color                                                                                                                                                                                               |
| `rating`          | _string_  | optional | `g`           | The rating string of [Gravatar](https://en.gravatar.com/site/implement/images). Possible values: `g`, `pg`, `r`, `x`. Note: `rating` type is case sensitive.                                                               |
| `fallback`        | _string_  | optional | `retro`       | The fallback string of [Gravatar](https://en.gravatar.com/site/implement/images). Possible values: `blank`, `indenticon`, `mp` (or `mm`), `monsterid`, `retro`, `robohash`, `wavatar`. Note: `fallback` is case sensitive. |  |
