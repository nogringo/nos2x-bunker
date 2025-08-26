# nos2x bunker

You Nsec is important and it should be only on in as few places as possible. Many nostr websites do not allow Bunker sign in even if it's the more secure option. This extension solve this probleme, It make every nostr website that allow nostr extension sign in to use your Bunker.

### notes and other stuff signed by an extension

## Nostr Signer Extension

Use this to sign [Nostr](https://github.com/nostr-protocol/nostr) events on web-apps without having to give them your keys.

It implements [NIP-07](https://github.com/nostr-protocol/nips/blob/master/07.md) and [NIP-46](https://github.com/nostr-protocol/nips/blob/master/46.md)

## Develop

To run the plugin from this code:

```
git clone https://github.com/nogringo/nos2x-bunker
cd nos2x-bunker
npm i
./build.js prod
```

then

1. go to `chrome://extensions`;
2. ensure "developer mode" is enabled on the top right;
3. click on "Load unpackaged";
4. select the `extension/` folder of this repository.

---

LICENSE: public domain.

Icon made by <a href="https://www.freepik.com" title="Freepik">Freepik</a> from <a href="https://www.flaticon.com/" title="Flaticon">www.flaticon.com</a>.
