# Boutique Diayma - TP .NET

## Auteur
MNN-MBAYE NDOUMBÉ NDIAYE

## Description
Projet e-commerce ASP.NET Core migré en .NET 8.  
Application de démonstration pour la gestion d’un catalogue de produits, panier et commandes.

## Étapes suivies

1. Clone du dépôt GitHub fourni.
2. Migration du projet vers .NET 8.
3. Correction des bugs :
   - Remplacement de `Quantity` par `Stock` dans `Views/Home/Index.cshtml`.
   - Suppression/ajustement de `Startup.cs` pour compatibilité .NET 8.
4. Création de mon propre dépôt GitHub pour stocker le projet.

## Bugs rencontrés
1. Vue `Index.cshtml` utilisait `@p.Quantity` alors que `Product` contient `Stock`.
2. `IHostingEnvironment` dans `Startup.cs` est obsolète et causait une erreur de compilation.

## Points d’arrêt posés
| Fichier | Ligne |
|---------|------|
| CartSummaryViewComponent.cs | 12 |
| ProductController.cs | 15 |
| OrderController.cs | 17 |
| CartController.cs | 15 |
| Startup.cs | 20 |

## Flow détaillé avant affichage des produits

1. `Program.Main()` → initialise WebApplication et services.
2. `Startup.ConfigureServices()` → configuration des services (MVC, session, localisation).
3. `Startup.Configure()` → configuration du pipeline HTTP.
4. Route `/` → `ProductController.Index()` → récupération des produits via `ProductService` et repository.
5. Exécution de la vue Razor `/Views/Home/Index.cshtml`.
6. (Optionnel) `CartSummaryViewComponent.InvokeAsync()` si inclus dans la vue.
7. Page HTML rendue dans le navigateur.

## Copyright
© 2025 DIAYMA - MNN

