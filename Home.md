Welcome to the ngx-chat wiki!

* [Documentation](https://pazznetwork.github.io/ngx-chat-ghpages/documentation/)
  * [ChatService](https://pazznetwork.github.io/ngx-chat-ghpages/documentation/interfaces/ChatService.html)
  * [ChatComponent (ngx-chat)](https://pazznetwork.github.io/ngx-chat-ghpages/documentation/components/ChatComponent.html)
* [Guides](#Guides)
  * [Replaceable Injectables](https://github.com/pazznetwork/ngx-chat/#user-content-installation-and-usage)
  * [Manipulating server managed roster items, e.g. transforming names or adding avatars](#user-content-manipulating-server-managed-roster-items-eg-transforming-names-or-adding-avatars)
  * [Providing a custom contact source](#user-content-providing-a-custom-contact-source)
  * [Adding own translations](#user-content-adding-own-translations)

## Guides
### Replaceable Injectables

One can use for example `@Inject(CHAT_SERVICE_TOKEN) private chatService: ChatService` in the constructor to use the provided service in your parent module `{provide: CHAT_SERVICE_TOKEN, useValue: newChatService}`.

```ts
/**
 * The chat service token gives you access to the main chat api and is implemented by default with an XMPP adapter,
 * you can always reuse the api and ui with a new service implementing the ChatService interface and providing the
 * said implementation with the token
 */
export const CHAT_SERVICE_TOKEN = new InjectionToken<ChatService>('ngxChatService');
```
```ts
/**
 * You can provide your own implementation for {@link LinkOpener} to override link opening e.g. when using Cordova.
 */
export const LINK_OPENER_TOKEN = new InjectionToken<LinkOpener>('ngxChatLinkOpener');
```
```ts
/**
 * Optional injectable token to handle contact clicks in the chat
 */
export const CONTACT_CLICK_HANDLER_TOKEN = new InjectionToken<ChatContactClickHandler>('ngxChatContactClickHandler');
```
```ts
/**
 * Optional injectable token to handle contact reports in the chat
 */
export const REPORT_USER_INJECTION_TOKEN = new InjectionToken<ReportUserService>('ngxChatReportUserService');
```