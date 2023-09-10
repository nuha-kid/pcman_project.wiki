Super cashier starts from inputting transaction class
class Transaction:
    def __init__(self):
        self.items = []  

Adding item
    def add_item(self, item_name, item_qty, item_price):
        if item_name and item_qty > 0 and item_price >= 0:
            self.items.append({
                "item_name": item_name,
                "item_qty": item_qty,
                "item_price": item_price
            })
            print(f"Added {item_qty} {item_name}(s) to the order.")
        else:
            print("Invalid input. Please provide a valid item name, quantity, and price.")

    def update_item_name(self, old_name, new_name):
        for item in self.items:
            if item["item_name"] == old_name:
                item["item_name"] = new_name

    def update_item_qty(self, item_name, new_qty):
        for item in self.items:
            if item["item_name"] == item_name:
                item["item_qty"] = new_qty

    def update_item_price(self, item_name, new_price):
        for item in self.items:
            if item["item_name"] == item_name:
                item["item_price"] = new_price

    def delete_item(self, item_name):
        self.items = [item for item in self.items if item["item_name"] != item_name]

    def reset_transaction(self):
        self.items = []

    def calculate_total_price(self):
        return sum(item["item_qty"] * item["item_price"] for item in self.items)

    def apply_discount(self, total_price):
        if total_price > 500_000:
            return total_price * 0.9  # get 10% discount
        elif total_price > 300_000:
            return total_price * 0.92  # get 8% discount
        elif total_price > 200_000:
            return total_price * 0.95  # get 5% discount
        else:
            return total_price

    def check_order(self):
        total_price = self.calculate_total_price()
        discounted_price = self.apply_discount(total_price)

        print("Order Details:")
        print("Number | Item Name | Item Qty | Item Price | Total Price")
        for i, item in enumerate(self.items, 1):
            print(f"{i} | {item['item_name']} | {item['item_qty']} | IDR{item['item_price']} | IDR{item['item_qty'] * item['item_price']}")
        print(f"Total Price before discount: IDR{total_price}")
        print(f"Total Price after discount: IDR{discounted_price}")

        return "Your order is right!" if discounted_price >= 0 else "Sorry, there's a false input"


