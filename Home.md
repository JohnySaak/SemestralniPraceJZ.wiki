# Wiki pro aplikaci "Semestrální Práce JZ"

## O aplikaci
Aplikace **Semestrální Práce JZ** je offline karetní hra pro Android, která umožňuje hráčům zobrazovat karty ze zamíchaného virtuálního balíčku. Každá karta má své vlastní pravidlo, které se načítá z online databáze **Firebase Firestore**. Aplikace je navržena tak, aby umožňovala plynulé a jednoduché hraní s minimálními interakcemi.

## Jak aplikace funguje
1. **Spuštění aplikace** – Po spuštění aplikace se zobrazí úvodní obrazovka s kartou lícem dolů.
2. **Podržení karty** – Hráč podrží kartu po dobu alespoň 1 sekundy, aby se karta otočila a zobrazila se její hodnota a pravidlo.
3. **Další karta** – Po uvolnění se automaticky zamíchá balíček a při dalším podržení se zobrazí další karta.
4. **Počítadlo karet** – Ve spodní části obrazovky se zobrazuje aktuální počet zbývajících karet v balíčku.
5. **Konec hry** – Jakmile jsou všechny karty vyčerpány, zobrazí se prázdná karta s hláškou "No cards left.".

## Online databáze pravidel
Aplikace využívá **Firebase Firestore**, odkud dynamicky načítá pravidla k jednotlivým kartám. Každá karta v databázi je uložena jako dokument, kde klíčem je číslo karty a hodnotou je text pravidla.

## Funkce
✅ **Interaktivní otočení karet** – podržením prstu na kartě se zobrazí její hodnota a pravidlo.
✅ **Dynamické načítání pravidel** – pravidla jsou stahována z online databáze Firebase Firestore.
✅ **Počítadlo zbývajících karet** – vždy vidíte, kolik karet ještě zbývá v balíčku.
✅ **Offline podpora** – pokud byla pravidla jednou načtena, lze aplikaci používat i bez připojení k internetu.
✅ **Automatické zamíchání balíčku** – při každém otočení karty se balíček automaticky zamíchá.

## Jak přispět
Chcete-li se podílet na vývoji aplikace, můžete přidat nové funkce, upravit pravidla nebo vylepšit vizuální stránku. Stačí vytvořit **pull request** v repozitáři na GitHubu.

## Budoucí vylepšení
🔹 Možnost výběru balíčku karet.
🔹 Přidání zvukových efektů.
🔹 Vylepšené animace při otočení karty.

---

Pokud máte jakékoliv dotazy nebo návrhy na vylepšení, neváhejte vytvořit issue v repozitáři!

