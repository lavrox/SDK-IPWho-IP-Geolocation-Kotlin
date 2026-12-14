# IPWho ([ipwho.org](https://www.ipwho.org)) Kotlin SDK

[![Kotlin](https://img.shields.io/badge/kotlin-1.9-7F52FF.svg)](https://kotlinlang.org/) [![license](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/lavrox/SDK-IPWho-IP-Geolocation-Kotlin/blob/main/LICENSE)

Official Kotlin client for the [IPWho](https://www.ipwho.org) IP Geolocation API. One call returns the **full** payload: geolocation, timezone, flag, currency, connection (ASN/ISP), security, and user-agent when present.

- Product: [ipwho.org](https://www.ipwho.org)
- API docs: [ipwho.org/docs](https://www.ipwho.org/docs)
- Get an API key: [ipwho.org/free-plan](https://www.ipwho.org/free-plan) (free [Lavrox](https://lavrox.com) account)
- Live API host: `https://api.ipwho.org`

## API key

Open a free [Lavrox](https://lavrox.com) account to get an API key for [IPWho](https://www.ipwho.org). Create your key at [ipwho.org/free-plan](https://www.ipwho.org/free-plan) — no credit card required.

## Installation

```kotlin
implementation("com.lavrox:ipwho-kotlin:2.0.0")
```

Use JDK 17 or newer and Kotlin/JVM 1.9.24 or newer (the release compiler and standard library version). The SDK uses the JDK's `HttpClient`, kotlinx.serialization JSON, and kotlinx.coroutines. Import the SDK from `com.ipwho.sdk`. Apply the serialization compiler plugin to your own project if you define your own `@Serializable` types.

## Quick Start

```kotlin
import com.ipwho.sdk.IpWhoClient
import kotlinx.coroutines.runBlocking

fun main() = runBlocking {
    val client = IpWhoClient(requireNotNull(System.getenv("IPWHO_API_KEY")))

    val resp = client.lookup("8.8.8.8")
    val me = client.me()
    val bulk = client.bulk(listOf("8.8.8.8", "1.1.1.1"))
    println(listOf(resp.data?.ip, me.data?.ip, bulk.data?.responseArray?.size))
}

```

The lookup methods `lookup`, `me`, and `bulk` are `suspend`.

```
IpGeoResponse
├── success
├── message
└── data: GeoData?
    ├── ip
    ├── geoLocation
    ├── timezone
    ├── flag
    ├── currency
    ├── connection
    ├── security
    └── userAgent
```

Read bulk results through `bulk.data?.responseArray`. Flat and nested rows preserve the server's order and duplicates. Check each row's `success`. A failed row can have an IP in `data.ip` and a diagnostic in `message`. When the server supplies only an error code, the SDK uses that code as the message.

The client sends your API key in the `Authorization` header, so it isn't part of the request URL.

## Reading the full response (8.8.8.8)

Live [IPWho](https://www.ipwho.org) values: United States, ASN 15169, America/Chicago, dial code +1.

```kotlin
val data = client.lookup("8.8.8.8").data
println(data?.ip) // 8.8.8.8

val geo = data?.geoLocation
println(geo?.country)       // United States
println(geo?.countryCode)   // US
println(geo?.continent)
println(geo?.continentCode)
println(geo?.capital)
println(geo?.region)
println(geo?.regionCode)
println(geo?.city)
println(geo?.postalCode)
println(geo?.dialCode)      // +1
println(geo?.isInEu)
println(geo?.latitude)
println(geo?.longitude)
println(geo?.accuracyRadius)

val tz = data?.timezone
println(tz?.timeZone) // America/Chicago
println(tz?.abbr)
println(tz?.offset)
println(tz?.isDst)
println(tz?.utc)
println(tz?.currentTime)

println(data?.flag?.flagIcon)    // 🇺🇸
println(data?.flag?.flagUnicode)

println(data?.currency?.code)
println(data?.currency?.namePlural) // US dollars

val conn = data?.connection
println(conn?.asnNumber)      // 15169
println(conn?.asnOrg)         // Google LLC
println(conn?.isp)
println(conn?.org)
println(conn?.domain)
println(conn?.connectionType) // Corporate

println(data?.security?.isVpn)
println(data?.security?.isTor)
println(data?.security?.isThreat)

println(data?.userAgent?.browser?.name)

println(client.me().data?.ip)

val bulk = client.bulk(listOf("8.8.8.8", "1.1.1.1"))
for (row in bulk.data?.responseArray.orEmpty()) {
    println("${row.data?.ip} ${if (row.success) row.data?.geoLocation?.country else row.message}")
}
```

`lookup` / `me` take `format` (`json`/`xml`/`csv`) and optional `fields`. For a successful XML or CSV reply, `data.ip` holds the raw response text. A JSON reply is decoded normally even when XML or CSV was requested. Omitted `data.ip` in a JSON field-filtered reply defaults to an empty string.

## API Reference

### `IpWhoClient(apiKey, client = defaultHttpClient(), baseUrl, requestTimeout)`

The SDK sends the key as `Authorization: Bearer`. `client` is a `java.net.http.HttpClient`. The default client disables redirects and has a 30-second connect timeout. `baseUrl` defaults to `https://api.ipwho.org`. Gateway path prefixes and existing routing queries are preserved. `requestTimeout` defaults to 30 seconds and covers the response body.

```kotlin
import com.ipwho.sdk.IpWhoClient
import java.net.http.HttpClient
import java.time.Duration

fun gatewayClient(apiKey: String) = IpWhoClient(
    apiKey = apiKey,
    client = HttpClient.newBuilder().connectTimeout(Duration.ofSeconds(5)).build(),
    baseUrl = "https://gateway.example/ipwho/v1?tenant=example",
    requestTimeout = Duration.ofSeconds(10)
)
```

### Errors

`IpWhoApiException(message, statusCode)` for API errors, including HTTP 429. A JSON failure envelope also throws `IpWhoApiException` on HTTP 200. Connection failures and timeouts throw `java.io.IOException` (including `java.net.http.HttpTimeoutException`). Cancelling the calling coroutine cancels the HTTP future.

## Type Definitions

```kotlin
data class GeoLocation(
    val continent: String? = null,
    val continentCode: String? = null,
    val country: String? = null,
    val countryCode: String? = null,
    val capital: String? = null,
    val region: String? = null,
    val regionCode: String? = null,
    val city: String? = null,
    val postalCode: String? = null,
    val dialCode: String? = null,
    val isInEu: Boolean? = null,
    val latitude: Double? = null,
    val longitude: Double? = null,
    val accuracyRadius: Double? = null
)
```

Also `Timezone`, `Flag`, `Currency` (`namePlural`), `Connection` (`asnNumber`, `asnOrg`, `connectionType`), `Security` (`isVpn`, `isTor`, `isThreat`), `UserAgent`. `@SerialName` matches the live wire (`postal_Code`, `flag_Icon`, `isVpn`).

## Troubleshooting

- Key: [ipwho.org](https://www.ipwho.org).
- HTTP 403: your key or plan doesn't allow the request, or it was blocked before reaching the API because of its `User-Agent`. The SDK sends `ipwho-kotlin-sdk/2.0.0`.
- Null nested objects on some IPs.

## Testing

```bash
./gradlew test
```

These tests need no API key: they run against a local stand-in server. `examples/test_ipwho.kt` is a live check, which uses lookups from your quota.

## Changelog

### v2.0.0

- Decodes flat bulk rows, handles partial failures, and supports raw CSV and XML with JSON fallback.
- Uses the JDK HTTP client and sends the key in the authorization header.

#### Migrating from 1.0.0

- Recompile all modules that construct `IpWhoClient` or call `IpWhoClient.defaultHttpClient()`. One-argument Kotlin source still compiles. Its previously compiled constructor call uses a Ktor-based JVM signature.
- Replace an injected Ktor client with `java.net.http.HttpClient` and configure its proxy, HTTP version, or connect timeout through the JDK builder. Review redirect settings before enabling them on a client that carries credentials. Declare Ktor separately if your application still uses it.
- Update Ktor-specific exception handling to catch `IOException` for transport failures. Keep using `IpWhoApiException` for API failures.
- Configure custom gateways to accept and forward the bearer header. Remove dependencies on the old `apiKey` query parameter.

### v1.0.0

- `lookup`, `me`, `bulk` matching [api.ipwho.org](https://api.ipwho.org)

## License

MIT License — see [LICENSE](LICENSE).

## Support

- Documentation: [ipwho.org/docs](https://www.ipwho.org/docs)
- Contact: [ipwho.org/contact](https://www.ipwho.org/contact)
- GitHub Issues: [lavrox/SDK-IPWho-IP-Geolocation-Kotlin](https://github.com/lavrox/SDK-IPWho-IP-Geolocation-Kotlin/issues)
- Website: [ipwho.org](https://www.ipwho.org)

---

[IPWho](https://www.ipwho.org) — a [Lavrox](https://lavrox.com) network API.

[Lavrox](https://lavrox.com) — Independent API infrastructure. Lower latency, lower cost.
