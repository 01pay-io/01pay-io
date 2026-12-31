[![01Pay: crypto payment gateway plugins and SDKs](.github/banner.png)](https://01pay.io)

# 01Pay: crypto payment gateway plugins and SDKs

[01Pay](https://01pay.io) is a crypto payment gateway for business. Accept USDT, USDC, Bitcoin, Ethereum, Solana and other coins on 24 networks on a website, in a billing panel, on a forum or in a Telegram bot. The fee is 0.4% of each credited payment, with no monthly cost. These are the official open-source plugins and SDKs.

[Website](https://01pay.io) · [API reference](https://app.01pay.io/docs) · [Pricing](https://01pay.io/pricing/) · [Create an account](https://app.01pay.io/?lang=en#register)

## Plugins

**Shops**

| Plugin | Works with |
|---|---|
| [WooCommerce](https://github.com/01pay-io/woocommerce-crypto-payment-gateway) | WooCommerce 6.0+, WordPress 5.8+, PHP 7.4+ |
| [PrestaShop](https://github.com/01pay-io/prestashop-crypto-payment-gateway) | PrestaShop 1.7.8, 8 and 9, PHP 7.4+ |
| [Magento 2](https://github.com/01pay-io/magento-2-crypto-payment-gateway) | Magento Open Source 2.4 and Mage-OS, PHP 8.1+ |
| [OpenCart](https://github.com/01pay-io/opencart-crypto-payment-gateway) | OpenCart 4 |
| [Easy Digital Downloads](https://github.com/01pay-io/easy-digital-downloads-crypto-payment-gateway) | Easy Digital Downloads 3, PHP 7.4+ |
| [Paid Memberships Pro](https://github.com/01pay-io/paid-memberships-pro-crypto-payment-gateway) | Paid Memberships Pro 3, PHP 7.4+ |

**Hosting billing**

| Plugin | Works with |
|---|---|
| [WHMCS](https://github.com/01pay-io/whmcs-crypto-payment-gateway) | WHMCS 8 |
| [WISECP](https://github.com/01pay-io/wisecp-crypto-payment-gateway) | WISECP, PHP 7.4+ |
| [Blesta](https://github.com/01pay-io/blesta-crypto-payment-gateway) | Blesta 5+, PHP 7.4+ |
| [FOSSBilling](https://github.com/01pay-io/fossbilling-crypto-payment-gateway) | FOSSBilling 0.8 |
| [Paymenter](https://github.com/01pay-io/paymenter-crypto-payment-gateway) | Paymenter with prices in USD |

**Forums and game servers**

| Plugin | Works with |
|---|---|
| [XenForo](https://github.com/01pay-io/xenforo-crypto-payment-gateway) | XenForo 2.2 and 2.3, PHP 7.4+ |
| [Invision Community](https://github.com/01pay-io/invision-community-crypto-payment-gateway) | Invision Community 4.7 with Commerce |
| [Azuriom](https://github.com/01pay-io/azuriom-crypto-payment-gateway) | Azuriom with the Shop plugin, currency USD |

## SDKs, bots and tools

| Language | What it is |
|---|---|
| [Node.js and TypeScript](https://github.com/01pay-io/crypto-payment-gateway-nodejs) | Crypto payment gateway SDK for Node.js and TypeScript |
| [Python](https://github.com/01pay-io/crypto-payment-gateway-python) | Crypto payment gateway SDK for Python |
| [PHP](https://github.com/01pay-io/crypto-payment-gateway-php) | Crypto payment gateway SDK for PHP |
| [Laravel](https://github.com/01pay-io/crypto-payment-gateway-laravel) | Crypto payment gateway for Laravel |
| [Go](https://github.com/01pay-io/crypto-payment-gateway-go) | Crypto payment gateway SDK for Go |
| [C# and .NET](https://github.com/01pay-io/crypto-payment-gateway-dotnet) | Crypto payment gateway SDK for C# and .NET |
| [Java and Kotlin](https://github.com/01pay-io/crypto-payment-gateway-java) | Crypto payment gateway SDK for Java and Kotlin |
| [Ruby](https://github.com/01pay-io/crypto-payment-gateway-ruby) | Crypto payment gateway SDK for Ruby and Rails |
| [Telegram bot, Python](https://github.com/01pay-io/telegram-crypto-payments-python) | Crypto payments for Telegram bots in Python |
| [Telegram bot, Node.js](https://github.com/01pay-io/telegram-crypto-payments-nodejs) | Crypto payments for Telegram bots in Node.js |
| [MCP](https://github.com/01pay-io/crypto-payments-mcp-server) | MCP server for crypto payments |
| [Postman](https://github.com/01pay-io/crypto-payment-api-postman) | Crypto payment API: Postman collection |

## Take the first payment

```bash
curl -s https://app.01pay.io/v1/checkouts \
  -H "Authorization: Bearer $ONEPAY_API_KEY" -H "Content-Type: application/json" \
  -d '{"order_id":"A-1001","amount_usd":49.90}'
```

Send the buyer to `pay_url` from the answer. Start with a test key (`01p_test_…`): test payments use no real money.

Questions about an account or a payment: [support@01pay.io](mailto:support@01pay.io).
