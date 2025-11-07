# Kalkulator-Sederhana
# kalkulator_interaktif.py
# Dibuat oleh: Asharyono

def tambah(a, b):
    return a + b

def kurang(a, b):
    return a - b

def kali(a, b):
    return a * b

def bagi(a, b):
    if b == 0:
        return "Error: Tidak bisa dibagi dengan nol!"
    return a / b

def main():
    while True:
        print("\n=== Kalkulator Sederhana ===")
        print("1. Tambah")
        print("2. Kurang")
        print("3. Kali")
        print("4. Bagi")
        print("5. Keluar")
        print("============================")

        pilihan = input("Pilih operasi (1/2/3/4/5): ")

        if pilihan == "5":
            print("Terima kasih sudah menggunakan kalkulator! 👋")
            break

        try:
            a = float(input("Masukkan angka pertama: "))
            b = float(input("Masukkan angka kedua: "))

            if pilihan == "1":
                hasil = tambah(a, b)
                operasi = "+"
            elif pilihan == "2":
                hasil = kurang(a, b)
                operasi = "-"
            elif pilihan == "3":
                hasil = kali(a, b)
                operasi = "×"
            elif pilihan == "4":
                hasil = bagi(a, b)
                operasi = "÷"
            else:
                print("Pilihan tidak valid!")
                continue

            print(f"Hasil: {a} {operasi} {b} = {hasil}")

        except ValueError:
            print("❌ Input tidak valid! Harap masukkan angka yang benar.")

if __name__ == "__main__":
    main()
