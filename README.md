import os
from uniswap import Uniswap
from web3 import Web3

# Настройки (из env vars)
provider_url = os.environ.get('PROVIDER')
private_key = os.environ.get('PRIVATE_KEY')
wallet_address = os.environ.get('WALLET_ADDRESS')

# Проверки
if not all([provider_url, private_key, wallet_address]):
    raise ValueError("Установи PROVIDER, PRIVATE_KEY и WALLET_ADDRESS в environment variables!")

# Инициализация Uniswap V2 (можно изменить на 3 для V3)
uniswap = Uniswap(
    address=wallet_address,
    private_key=private_key,
    version=2,  # Uniswap V2
    provider=provider_url
)

# Пример токенов (Ethereum mainnet адреса)
# Токен для продажи (input): USDC
usdc_address = '0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48'
# Токен для покупки (output): DAI
dai_address = '0x6B175474E89094C44Da98b954EedeAC495271d0F'
# ETH для расчётов (если нужно)
eth_address = '0x0000000000000000000000000000000000000000'  # Не используется напрямую

def get_token_balance(token_address):
    """Получить баланс токена"""
    if token_address == eth_address:
        balance = uniswap.w3.eth.get_balance(wallet_address)
        return uniswap.w3.from_wei(balance, 'ether')
    else:
        balance = uniswap.get_token_balance(token_address)
        return balance / 10**18  # Пример для 18 decimals, подкорректируй для USDC (6 decimals)

def approve_token(token_address, amount_wei):
    """Одобрить токен для роутера Uniswap"""
    print(f"Одобряем {amount_wei} единиц {token_address}...")
    tx_hash = uniswap.make_trade(
        token_in_address=token_address,
        token_out_address=eth_address,  # Approve to ETH для простоты
        amount_in_wei=amount_wei,
        recipient=wallet_address,
        deadline=180,  # 3 минуты
        slippage=0.05  # 5% slippage
    )
    print(f"Одобрение отправлено: {tx_hash.hex()}")

def perform_swap(token_in, token_out, amount_wei):
    """Выполнить свап"""
    print(f"Свап {amount_wei} {token_in} на {token_out}...")
    tx_hash = uniswap.make_trade(
        token_in_address=token_in,
        token_out_address=token_out,
        amount_in_wei=amount_wei,
        recipient=wallet_address,
        deadline=180,
        slippage=0.05
    )
    print(f"Свап отправлен! Tx hash: {tx_hash.hex()}")
    return tx_hash

if __name__ == "__main__":
    # Проверяем балансы
    print("Подключение к сети...")
    print(f"Адрес кошелька: {wallet_address}")
    usdc_balance = get_token_balance(usdc_address)
    print(f"Баланс USDC: {usdc_balance}")

    if usdc_balance < 1:  # Минимум 1 USDC
        print("Недостаточно USDC! Заполни кошелёк.")
        exit(1)

    # Сумма для свапа (в wei, для USDC — 6 decimals, так что 1 USDC = 1_000_000 wei)
    amount_to_swap_wei = 1_000_000  # 1 USDC

    # Одобрение (если нужно, проверь вручную через Etherscan)
    approve_token(usdc_address, amount_to_swap_wei)

    # Выполняем свап
    tx = perform_swap(usdc_address, dai_address, amount_to_swap_wei)

    # Проверяем новый баланс DAI
    dai_balance_after = get_token_balance(dai_address)
    print(f"Новый баланс DAI: {dai_balance_after}")
