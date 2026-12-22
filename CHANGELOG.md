# Changelog

All notable changes to Flooring Calculator for WooCommerce. The wp.org readme carries the same entries in short form.

## 1.0.8

- Room calculator: customers can add several rooms, areas and perimeters are summed up. An incomplete room is reported instead of ignored.
- New setting "Show price per m², m or kg" for product lists and the product page, off by default. Variable products show the lowest price, each variation its own.
- Fix: amounts of 1,000 and more were read wrongly once the field showed a thousands separator ("1.234,50" became 1.234).
- Fix: total price and tax note follow the WooCommerce tax settings. "incl. VAT" no longer shows in shops without tax or with net prices.
- Fix: areas keep their decimals in shops that show prices without decimals.
- Tested with WordPress 7.2, WooCommerce 11.4 and PHP 8.6.

## 1.0.7

- Variable products: the calculator, total price box and add to cart button line up when a product sample plugin adds margins to the variation form.

## 1.0.6

- Goods sold by the meter: cart, order, emails and invoices show the ordered length, for example "Length: 6.00 m".

## 1.0.5

- Mobile: the plus and minus buttons of the area field and the quantity field line up.
- The total price box and add to cart button no longer shift sideways when a product sample plugin adds margins to the cart form.

## 1.0.4

- Waste per product: each product can set its own waste percentage, an empty field uses the shop default.
- Separate waste default for skirting boards and goods sold by the meter (off by default).
- Goods sold by the meter: waste checkbox inside the room calculator.
- Quick edit and bulk edit for the waste percentage.
- The filter `caqc_waste_percent` now also receives the product and the waste group. It no longer applies to adhesive and piece products.
- Adhesive: changing the number of containers updates the area to be glued.
- Cart, checkout and order show the total weight for adhesives.
- Layout: calculator, total price box and room calculator look consistent in more themes, also on mobile and on variable products.
- Prefilled fields are selected on tap, so typing replaces the old value.

## 1.0.3

- The unit stays behind the quantity field when the theme reorders the field (for example Woodmart on variable products).

## 1.0.2

- Hide the internal marker of saved order lines in the order screen.

## 1.0.1

- The area or length is now saved with each order line, so it shows in the order screen, in the order emails to the shop and on invoices.

## 1.0.0

- First public release. Derived from the in-house plugin cms-quantity-calculator 1.3.0, English source strings, German translations bundled, no update checker.
