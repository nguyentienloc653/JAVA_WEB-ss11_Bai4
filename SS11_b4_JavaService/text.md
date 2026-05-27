# Phan 1 - Phan tich logic: Tac dong cua cac loai do phu ma nguon
## 1. Vi sao Line Coverage cao nhung van co the con nhieu loi logic?

Line Coverage la chi so cho biet co bao nhieu dong code da duoc chay khi thuc hien bo test. Vi du, neu du an dat 90% Line Coverage, dieu do co nghia la 90% so dong code da duoc thuc thi it nhat mot lan trong qua trinh kiem thu.

Tuy nhien, con so nay chua du de khang dinh rang he thong da duoc kiem thu tot. Mot dong code duoc chay qua khong co nghia la moi tinh huong lien quan den dong code do deu da duoc kiem tra. Day chinh la ly do khien mot du an co Line Coverage rat cao nhung van co the con nhieu loi logic.

Trong thuc te, nhieu bo test chi tap trung vao cac luong xu ly thanh cong, hay con goi la "happy path". Vi du, he thong quan ly don hang co the da duoc test truong hop tao don thanh cong, thanh toan thanh cong, ap dung ma giam gia thanh cong. Nhung cac truong hop that bai nhu ma giam gia het han, so luong san pham vuot qua ton kho, don hang da giao nhung van bi huy, hoac nguoi dung khong du quyen thao tac lai chua duoc kiem tra day du.

Vi vay, Line Coverage cao doi khi chi cho thay rang code da duoc "cham toi", chu chua chung minh duoc rang logic nghiep vu da duoc kiem tra chat che. Mot test co the goi vao ham, lam cho nhieu dong code duoc tinh la da cover, nhung neu test khong kiem tra dung ket qua dau ra hoac khong di qua cac nhanh dieu kien quan trong thi loi van co the bi bo sot.

Mot so nguyen nhan pho bien khien Line Coverage cao nhung bug van lot len staging gom:

- Bo test chu yeu kiem tra cac kich ban thanh cong, chua kiem tra du cac kich ban that bai.
- Cac nhanh `else`, `catch`, `default` hoac cac truong hop bien nhu gia tri rong, so luong bang 0, ton kho khong du, ma giam gia het han... chua duoc test.
- Test co chay qua code nhung assertion con yeu, chi kiem tra ham khong loi chu chua kiem tra hanh vi nghiep vu co dung khong.
- Cac dieu kien phuc tap nhu `if (paid && stockAvailable && !cancelled)` chua duoc kiem tra voi nhieu to hop true/false khac nhau.
- Mot so test duoc viet chi de tang coverage, nhung khong thuc su mo phong tinh huong nguoi dung hoac nghiep vu thuc te.

Noi cach khac, Line Coverage tra loi cau hoi: "Dong code nay da tung duoc chay chua?". Nhung de danh gia chat luong test, ta con can tra loi cau hoi quan trong hon: "Cac quyet dinh logic trong code da duoc kiem tra day du chua?".

## 2. Phan biet Line Coverage va Branch Coverage

### Line Coverage

Line Coverage do ty le dong lenh da duoc thuc thi khi chay test.

Cong thuc co ban:

```text
Line Coverage = So dong code da duoc thuc thi / Tong so dong code can kiem thu
```

Vi du:

```java
if (orderTotal > 0) {
    status = "VALID";
}
```

Neu test truyen vao `orderTotal = 100`, cau lenh `if` va dong gan `status = "VALID"` deu duoc chay. Khi do Line Coverage cua doan code nay co the rat cao. Nhung test van chua kiem tra truong hop `orderTotal <= 0`, tuc la truong hop don hang khong hop le.

Diem manh cua Line Coverage la de hieu va de theo doi. Tuy nhien, diem yeu cua no la chi quan tam code co duoc chay hay khong, chu khong quan tam cac huong xu ly khac nhau cua logic da duoc kiem tra day du hay chua.

### Branch Coverage

Branch Coverage do ty le cac nhanh logic da duoc thuc thi. Moi cau lenh re nhanh nhu `if/else`, `switch`, toan tu ba ngoi hoac cac dieu kien boolean deu co the tao ra nhieu huong xu ly khac nhau.

Cong thuc co ban:

```text
Branch Coverage = So nhanh logic da duoc thuc thi / Tong so nhanh logic can kiem thu
```

Vi du:

```java
if (orderTotal > 0) {
    status = "VALID";
} else {
    status = "INVALID";
}
```

De dat Branch Coverage day du cho doan code tren, bo test can co it nhat hai truong hop:

- Mot test voi `orderTotal > 0` de di vao nhanh true.
- Mot test voi `orderTotal <= 0` de di vao nhanh false.

Nhu vay, Line Coverage tap trung vao viec dong code co duoc chay hay khong, con Branch Coverage tap trung vao viec tung quyet dinh logic da duoc kiem tra o cac huong khac nhau hay chua.

## 3. Vi sao Branch Coverage quan trong hon khi tim loi logic tiem an?

Trong cac he thong nghiep vu nhu He thong Quan ly Don hang, loi thuong khong nam o viec chuong trinh co chay hay khong, ma nam o viec chuong trinh ra quyet dinh co dung hay khong.

Vi du, he thong can quyet dinh:

- Don hang co du dieu kien thanh toan hay khong.
- San pham co con du ton kho hay khong.
- Ma giam gia co con hop le hay da het han.
- Nguoi dung co du quyen huy don hay khong.
- Don hang da giao roi thi co con duoc phep huy hay khong.

Nhung quyet dinh nay thuong duoc viet bang `if/else`, `switch` hoac cac dieu kien boolean. Neu chi nhin Line Coverage, doi QA co the thay rang cac dong code lien quan da duoc chay va nghi rang phan do da an toan. Nhung thuc te, co the test moi chi di qua mot nhanh, con nhanh con lai chua tung duoc kiem tra.

Branch Coverage quan trong trong truong hop nay vi no buoc bo test phai quan tam den ca hai mat cua mot dieu kien: truong hop dung va truong hop sai. Nho do, cac luong xu ly it gap hon, dac biet la luong that bai va cac edge case, se de duoc phat hien hon.

Voi muc tieu cua du an la co it hon 2 loi nghiem trong moi thang tren moi truong staging, chi theo doi Line Coverage la chua du. Doi QA can theo doi them Branch Coverage de biet lieu cac quy tac nghiep vu quan trong da duoc kiem thu day du o ca kich ban thanh cong va that bai hay chua.

Co the hieu ngan gon nhu sau: Line Coverage cho biet code da duoc chay qua, con Branch Coverage cho biet logic da duoc thu thach qua cac huong xu ly khac nhau.

## 4. Vi du 1: Kiem tra ma giam gia

### Ma nguon minh hoa

```java
public double calculateDiscount(String couponCode, double orderTotal) {
    double discount = 0;

    if (couponCode != null && couponCode.equals("SALE10")) {
        discount = orderTotal * 0.10;
    }

    return discount;
}
```

### Test hien tai

```java
@Test
void shouldApplyDiscountWhenCouponIsSale10() {
    double discount = calculateDiscount("SALE10", 1000);
    assertEquals(100, discount);
}
```

### Van de neu chi nhin Line Coverage

Voi test tren, gan nhu toan bo cac dong trong ham deu duoc chay: dong khai bao `discount`, cau lenh `if`, dong tinh giam gia va dong `return`. Vi vay, Line Coverage cua ham nay co the dat muc rat cao, tham chi la 100%.

Tuy nhien, test moi chi kiem tra truong hop ma giam gia hop le. Cac truong hop khac van chua duoc kiem tra, chang han:

- `couponCode = null`.
- `couponCode = "EXPIRED"`.
- `couponCode = ""`.
- `couponCode = "sale10"` sai chu hoa, chu thuong.

Neu he thong co loi o cach xu ly ma khong hop le, bo test hien tai se khong phat hien ra. Vi du, neu yeu cau nghiep vu la ma khong hop le phai tra ve 0, hoac phai hien thi thong bao loi cu the, thi test hien tai chua du de dam bao dieu do.

### Branch Coverage se giup phat hien dieu gi?

Trong cau lenh `if`, co hai nhanh can quan tam:

- Nhanh true: ma giam gia la `SALE10`.
- Nhanh false: ma giam gia khong hop le hoac bi null.

Test hien tai chi di qua nhanh true. Neu theo doi Branch Coverage, bao cao coverage se cho thay nhanh false chua duoc kiem tra. Khi do, QA can bo sung them cac test nhu:

```java
@Test
void shouldReturnZeroWhenCouponIsInvalid() {
    double discount = calculateDiscount("EXPIRED", 1000);
    assertEquals(0, discount);
}

@Test
void shouldReturnZeroWhenCouponIsNull() {
    double discount = calculateDiscount(null, 1000);
    assertEquals(0, discount);
}
```

Nho Branch Coverage, doi QA se nhan ra rang ham khong chi can duoc test o truong hop co giam gia, ma con phai duoc test o truong hop khong du dieu kien giam gia.

## 5. Vi du 2: Kiem tra trang thai huy don hang

### Ma nguon minh hoa

```javascript
function canCancelOrder(order) {
    if (order.status === "DELIVERED") {
        return false;
    }

    if (order.status === "CANCELLED") {
        return false;
    }

    return true;
}
```

### Test hien tai

```javascript
test("should allow cancelling pending order", () => {
    const order = { status: "PENDING" };
    expect(canCancelOrder(order)).toBe(true);
});
```

### Van de neu chi nhin Line Coverage

Test tren kiem tra truong hop don hang dang cho xu ly (`PENDING`) va duoc phep huy. Khi test chay, hai cau lenh `if` deu duoc thuc thi, sau do ham tra ve `true`.

Neu chi nhin Line Coverage, doan code nay co ve da duoc kiem tra kha tot vi nhieu dong da duoc chay. Nhung thuc te, hai dong `return false` trong cac truong hop khong duoc phep huy van chua tung duoc chay.

Dieu nay rat nguy hiem voi nghiep vu don hang. Vi du, neu lap trinh vien vo tinh sua sai logic nhu sau:

```javascript
if (order.status === "DELIVERED") {
    return true; // bug: don da giao lai van duoc phep huy
}
```

Test hien tai van co the pass, vi no chi kiem tra don hang `PENDING`, khong kiem tra don hang `DELIVERED`.

### Branch Coverage se giup phat hien dieu gi?

Ham `canCancelOrder` co ba huong xu ly quan trong:

- Neu trang thai la `DELIVERED`, don hang khong duoc huy.
- Neu trang thai la `CANCELLED`, don hang khong duoc huy.
- Neu trang thai la `PENDING` hoac trang thai hop le khac, don hang duoc huy.

Test hien tai chi kiem tra huong xu ly cuoi cung. Branch Coverage se chi ra rang hai nhanh true cua cac cau lenh `if` chua duoc kiem tra. De hoan thien hon, QA can bo sung:

```javascript
test("should not allow cancelling delivered order", () => {
    const order = { status: "DELIVERED" };
    expect(canCancelOrder(order)).toBe(false);
});

test("should not allow cancelling already cancelled order", () => {
    const order = { status: "CANCELLED" };
    expect(canCancelOrder(order)).toBe(false);
});
```

Khi co cac test nay, neu logic o trang thai `DELIVERED` hoac `CANCELLED` bi sua sai, test se that bai ngay. Day la dieu ma Line Coverage don thuan kho the hien ro, con Branch Coverage thi chi ra truc tiep nhanh nao dang bi bo sot.

## 6. Ket luan

Line Coverage la mot chi so huu ich, nhung khong nen duoc xem la thuoc do duy nhat de danh gia chat luong bo test. Mot du an dat 90% Line Coverage van co the con nhieu loi logic neu cac nhanh dieu kien, cac kich ban that bai va cac truong hop bien chua duoc kiem thu day du.

Branch Coverage giup nhin sau hon vao chat luong kiem thu, vi no cho biet cac quyet dinh logic trong chuong trinh da duoc kiem tra o nhung huong nao. Doi voi He thong Quan ly Don hang, day la chi so rat quan trong vi hau het loi nghiem trong thuong xuat hien o cac quy tac nghiep vu nhu thanh toan, ton kho, ma giam gia, phan quyen, huy don va trang thai don hang.

De giam so loi nghiem trong lot len staging, doi QA nen ket hop Line Coverage voi Branch Coverage, dong thoi thiet ke test case dua tren nghiep vu thuc te. Khi moi tinh nang quan trong deu co du kich ban thanh cong, that bai va edge case, bo test se phan anh chat luong he thong chinh xac hon thay vi chi tao cam giac an toan tu mot con so coverage cao.
