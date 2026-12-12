# FreshTomato driver findings (static firmware review)

Source image: `FreshTometo.trx`
SHA-256: `72661430c3e25ed731af94922685b292e2c425534fa3f5685e4f1ce5d056951c`
Extracted from the SquashFS filesystem at TRX offset `1699976`.
This is static analysis only; no firmware code was executed and no router was contacted.

## Confirmed web UI paths

The primary configuration page is `/basic-network.asp`. It contains one HTML form:

- method: `POST`
- action: `tomato.cgi`
- hidden fields include `_nextpage=basic-network.asp`, `_nextwait=10`, `_reboot=0`, `_service=*`, `_moveip=0`
- the shared JavaScript submit helper adds the current `_http_id` hidden field before a normal form submission.
- the UI has an async/AJAX submit path too; its exact request/response handling must be mirrored only after reviewing the remaining helper code and a controlled capture from a matching router.

A driver must first authenticate using the router's own supported login flow, retain the authenticated session/cookies, and obtain the current `http_id` from the authenticated page/runtime. Do not hard-code or guess this value.

## Wireless settings mapping

The primary radio interfaces are dynamically enumerated by the firmware using `wl_ifaces` and `wl_unit(uidx)`; the page loops over those interfaces. It is not safe to assume that every device has exactly wl0 and wl1.

For each primary wireless unit `u`, the page submits fields including:

- SSID: `wl{u}_ssid`
- security mode: `wl{u}_security_mode`
- encryption: `wl{u}_crypto`
- WPA personal key: `wl{u}_wpa_psk`
- radio enabled: `wl{u}_radio`
- broadcast/hidden state: `wl{u}_closed`
- band selection: `wl{u}_nband`
- channel: `wl{u}_channel`

The UI also derives compatibility fields before submitting, including `wl{u}_akm`, `wl{u}_auth_mode`, `wl{u}_wep`, `wl{u}_auth`, `wl{u}_gmode`, `wl{u}_nmode`, `wl{u}_nmcsidx`, `wl{u}_nreqd`, `wl{u}_nctrlsb`, and `wl{u}_nbw`. Therefore a minimal SSID/password-only POST may not reproduce the official UI's behavior correctly. Use the same UI field mapping and preserve all unrelated values.

The page labels each interface by band when firmware metadata provides a single band (2.4 GHz or 5 GHz). The actual supported radios/bands are discovered dynamically; do not assume dual-band.

## PPPoE mapping

The WAN section is also on `/basic-network.asp`. For the primary WAN, confirmed fields include:

- connection type: `wan_proto` (option value `pppoe`)
- username: `wan_ppp_username`
- password: `wan_ppp_passwd`
- service name: `wan_ppp_service`

Additional PPP-related settings exist. For secondary WAN indices the page uses names such as `wan2_ppp_username` and `wan2_ppp_passwd`; only expose those if the device UI actually enumerates those WANs.

## Save / apply behavior

The Save handler validates the full page, prepares hidden wireless compatibility values and WAN fields, then submits the form to `tomato.cgi`. The hidden `_service=*` asks the firmware's own CGI layer to apply the selected configuration/service actions. The UI uses a 10-second next-wait value. Do not assume that HTTP 200 alone means the radio or PPP session has successfully restarted; verify by re-reading configuration and status after the router reports completion.

## Implementation guidance

1. Implement this as a dedicated FreshTomato adapter, not a generic Tomato assumption.
2. Discover radio units/bands from the authenticated page data, then map each unit to its band label.
3. Read the existing page state before constructing any POST; preserve all unrelated form fields.
4. Submit through the authenticated session to the relative endpoint `tomato.cgi`, with the current `_http_id` and page hidden fields.
5. Require an explicit confirmation before changing credentials or applying settings.
6. After save, re-read the page/status and report verified results; if the connection drops due to SSID/password changes, report that reconnection is required.
7. Never log or persist plaintext PPPoE/Wi-Fi passwords.

## Not yet established

Static extraction alone does not prove the exact authentication handshake, cookie behavior, server-side validation, or all CGI response semantics. Those require either the remaining firmware server-side implementation or a controlled, authorized HTTP capture from a compatible FreshTomato router. Do not invent these details.
