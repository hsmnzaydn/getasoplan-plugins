<img src="plugins/getasoplan/assets/logo.png" alt="getasoplan" width="72">

# getasoplan

You build the app. getasoplan helps your AI agent handle the store page.

- Find keywords people search for and see who ranks for them
- Draft titles, subtitles and descriptions within store limits
- Plan localized screenshots, creative assets, purchases, events and growth checks using supported tools
- Review every change before it goes to the App Store or Google Play

It runs in the AI agent you already use. getasoplan does not guarantee rankings or downloads.

## Claude Code

```
/plugin marketplace add hsmnzaydn/getasoplan-plugins
/plugin install getasoplan@getasoplan
```

Then open `/mcp`, choose getasoplan and sign in.

## First message

> Run a complete, evidence-based ASO audit for one of my apps on getasoplan. Do every supported read and draft step, and show what still needs approval or a real capture.

The `getasoplan-aso` skill guides the complete ASO workflow. It discovers the tools available in the connected server, separates existing data from generated drafts, and does not treat a store-ready listing as proof of ranking improvement. It does not require local executable code.

## Cost

Free for one app, one store language and one send to the store. After that, $5 a month.

## Your data

The plugin only connects your agent to `https://getasoplan.com/api/mcp`. It contains no hosted service code or executable scripts; the skill is written guidance. You sign in on getasoplan.com and can disconnect there at any time. See the [privacy policy](https://getasoplan.com/privacy).

[Website](https://getasoplan.com/?utm_source=github&utm_medium=plugin) · [Setup guides](https://getasoplan.com/guides) · [Support](https://getasoplan.com/support)

## License

This integration repository is [MIT licensed](LICENSE). The separate hosted getasoplan service is not licensed by this repository.
