# Ruby OpenID

<a href="https://github.com/ruby-openid">
<img alt="Ruby OpenID logo by Aboling0, CC BY-SA 4.0" align="right" width="192" height="192" hspace="30" src="https://logos.galtzo.com/assets/images/ruby-openid/avatar-192px.svg">
</a>

[![Ruby Users Forum][ruby-forum-img]][ruby-forum]
[![Live Chat on Discord][discord-img]][discord]

<!-- kettle-sponsors:shields:start -->
<a href="#corporate-sponsorship"><img src="https://logos.galtzo.com/assets/images/sponsors/shield/healthsherpa.svg" alt="sponsor: HealthSherpa"></a> <a href="#corporate-sponsorship"><img src="https://logos.galtzo.com/assets/images/sponsors/shield/microsoft.svg" alt="compute: Microsoft"></a> <a href="#corporate-sponsorship"><img src="https://logos.galtzo.com/assets/images/sponsors/shield/github.svg" alt="services: GitHub"></a>
<!-- kettle-sponsors:shields:end -->

Ruby OpenID maintains Ruby libraries for OpenID v2 and related integrations.

OpenID v2 is not OpenID Connect. OpenID v2, finalized in 2007, is the predecessor standard. OIDC began formulation in 2011 and is the successor standard. OpenID v2 is not based on OAuth 2, while OIDC is.

The ruby-openid stack is old-standard infrastructure that still has users. These projects keep that software installable, documented, tested, and easier to migrate or integrate with modern Ruby applications.

For support, migration questions, and release coordination, use [Ruby Users Forum][ruby-forum] or [Discord][discord].

## Community And Support

Use [Ruby Users Forum][ruby-forum] for longer support threads and migration
notes. Discord is available for live coordination.

### Financial Support

Support Ruby OpenID through [Open Collective][fund],
[GitHub Sponsors][sponsor], or [Liberapay][liberapay].

### Corporate Sponsorship

<!-- kettle-sponsors:cards:start -->
<a href="https://healthsherpa.com"><picture><source media="(max-width: 600px)" srcset="https://logos.galtzo.com/assets/images/sponsors/phone/healthsherpa.svg"><img src="https://logos.galtzo.com/assets/images/sponsors/healthsherpa.svg" align="top" alt="Sponsor: HealthSherpa - GitHub Sponsors =&gt; @pboling (maintainer)"></picture></a> <a href="https://opensource.microsoft.com"><picture><source media="(max-width: 600px)" srcset="https://logos.galtzo.com/assets/images/sponsors/phone/microsoft.svg"><img src="https://logos.galtzo.com/assets/images/sponsors/microsoft.svg" align="top" alt="Sponsor: Microsoft - Azure compute resources"></picture></a> <a href="https://github.com"><picture><source media="(max-width: 600px)" srcset="https://logos.galtzo.com/assets/images/sponsors/phone/github.svg"><img src="https://logos.galtzo.com/assets/images/sponsors/github.svg" align="top" alt="Sponsor: GitHub - Copilot Max"></picture></a>

<sub>Create sponsorship badges for your project with [kettle-sponsors](https://github.com/kettle-dev/kettle-sponsors).</sub>
<!-- kettle-sponsors:cards:end -->

## Projects

| Gem | Description | Downloads | Current CI | Funding |
| --- | --- | --- | --- | --- |
| [omniauth-openid](https://github.com/ruby-openid/omniauth-openid) | OpenID strategy for OmniAuth. | [![omniauth-openid][rd-omniauth-openid-img]][rd-omniauth-openid] | [![Current][ci-omniauth-openid-img]][ci-omniauth-openid] | [Open Collective][fund] / [GitHub Sponsors][sponsor] / [Liberapay][liberapay] |
| [rack-openid](https://github.com/ruby-openid/rack-openid) | HTTP-oriented API around the ruby-openid library. | [![rack-openid][rd-rack-openid-img]][rd-rack-openid] | [![Current][ci-rack-openid-img]][ci-rack-openid] | [Open Collective][fund] / [GitHub Sponsors][sponsor] / [Liberapay][liberapay] |
| [ruby-openid](https://github.com/ruby-openid/ruby-openid) | Library for consuming and serving OpenID identities. | [![ruby-openid][rd-ruby-openid-img]][rd-ruby-openid] | [![Current][ci-ruby-openid-img]][ci-ruby-openid] | [Open Collective][fund] / [GitHub Sponsors][sponsor] / [Liberapay][liberapay] |
| [open_id_authentication](https://github.com/ruby-openid/open_id_authentication) | Rails-facing OpenID authentication wrapper. | [![open_id_authentication][rd-open-id-authentication-img]][rd-open-id-authentication] | - | [Open Collective][fund] / [GitHub Sponsors][sponsor] / [Liberapay][liberapay] |
| [rots](https://github.com/ruby-openid/rots) | OpenID server for testing OpenID client implementations. | [![rots][rd-rots-img]][rd-rots] | - | [Open Collective][fund] / [GitHub Sponsors][sponsor] / [Liberapay][liberapay] |
| [masq2](https://github.com/ruby-openid/masq2) | Mountable Rails engine for OpenID 2.0 server and identity provider behavior. | [![masq2][rd-masq2-img]][rd-masq2] | [![Current][ci-masq2-img]][ci-masq2] | [Open Collective][fund] / [GitHub Sponsors][sponsor] / [Liberapay][liberapay] |

Use [my gems](https://rubygems.org/profiles/pboling)? Join the forum or Discord and let me know where they help.

[ruby-forum]: https://www.rubyforum.org/tag/ruby-openid
[ruby-forum-img]: https://img.shields.io/discourse/topics?server=https%3A%2F%2Fwww.rubyforum.org&style=flat&logo=discourse&label=Ruby%20Users%20Forum
[discord]: https://discord.gg/3qme4XHNKN
[discord-img]: https://raster.shields.io/discord/1373797679469170758?style=flat&logo=discord&label=Discord
[fund]: https://opencollective.com/ruby-openid
[sponsor]: https://github.com/sponsors/pboling
[liberapay]: https://liberapay.com/pboling/donate
[rd-omniauth-openid]: https://bestgems.org/gems/omniauth-openid
[rd-omniauth-openid-img]: https://img.shields.io/gem/rd/omniauth-openid.svg
[ci-omniauth-openid]: https://github.com/ruby-openid/omniauth-openid/actions/workflows/current.yml
[ci-omniauth-openid-img]: https://github.com/ruby-openid/omniauth-openid/actions/workflows/current.yml/badge.svg
[rd-rack-openid]: https://bestgems.org/gems/rack-openid
[rd-rack-openid-img]: https://img.shields.io/gem/rd/rack-openid.svg
[ci-rack-openid]: https://github.com/ruby-openid/rack-openid/actions/workflows/current.yml
[ci-rack-openid-img]: https://github.com/ruby-openid/rack-openid/actions/workflows/current.yml/badge.svg
[rd-ruby-openid]: https://bestgems.org/gems/ruby-openid
[rd-ruby-openid-img]: https://img.shields.io/gem/rd/ruby-openid.svg
[ci-ruby-openid]: https://github.com/ruby-openid/ruby-openid/actions/workflows/current.yml
[ci-ruby-openid-img]: https://github.com/ruby-openid/ruby-openid/actions/workflows/current.yml/badge.svg
[rd-open-id-authentication]: https://bestgems.org/gems/open_id_authentication
[rd-open-id-authentication-img]: https://img.shields.io/gem/rd/open_id_authentication.svg
[rd-rots]: https://bestgems.org/gems/rots
[rd-rots-img]: https://img.shields.io/gem/rd/rots.svg
[rd-masq2]: https://bestgems.org/gems/masq2
[rd-masq2-img]: https://img.shields.io/gem/rd/masq2.svg
[ci-masq2]: https://github.com/ruby-openid/masq2/actions/workflows/current.yml
[ci-masq2-img]: https://github.com/ruby-openid/masq2/actions/workflows/current.yml/badge.svg
