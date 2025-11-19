<template>
    <!-- HEADER -->
    <header>
        <!-- TOP HEADER -->
        <div id="top-header">
            <div class="container">
                <ul class="header-links pull-left">
                    <li><a href="#"><i class="fa fa-phone"></i> +0229-01-00-00-00-00 </a></li>
                    <li><a href="#"><i class="fa fa-envelope-o"></i> email@email.com</a></li>
                    <li><a href="#"><i class="fa fa-map-marker"></i> 1734 Cotonou Littoral, Bénin</a></li>
                </ul>
                <ul class="header-links pull-right">
                    <li><a href="#"><i class="fa fa-dollar"></i> FCFA </a></li>
                    <li><a href="#"><i class="fa fa-user-o"></i> Mon compte</a></li>
                </ul>
            </div>
        </div>
        <!-- /TOP HEADER -->

        <!-- MAIN HEADER -->
        <div id="header">
            <!-- container -->
            <div class="container">
                <!-- row -->
                <div class="row">
                    <!-- LOGO -->
                    <div class="col-md-3">
                        <div class="header-logo">
                            <a href="#" class="logo">
                                <img src="/img/logo.png" alt="image_de_logo">
                            </a>
                        </div>
                    </div>
                    <!-- /LOGO -->

                    <!-- SEARCH BAR -->
                    <div class="col-md-6">
                        <div class="header-search">
                            <form>
                                <select class="input-select">
                                    <option value="0">catégories</option>
                                    <option value="1">Lorem 01</option>
                                    <option value="1">Lorem 02</option>
                                </select>
                                <input class="input" placeholder="Rechercher ici">
                                <button class="search-btn">Recherche</button>
                            </form>
                        </div>
                    </div>
                    <!-- /SEARCH BAR -->

                    <!-- ACCOUNT -->
                    <div class="col-md-3 clearfix">
                        <div class="header-ctn">
                            <!-- Favoris -->
                            <div>
                                <a href="#">
                                    <i class="fa fa-heart-o"></i>
                                    <span>Favoris</span>
                                    <div class="qty">2</div>
                                </a>
                            </div>
                            <!-- /Favoris -->

                            <!-- Cart -->
                            <div class="dropdown">
                                <a class="dropdown-toggle" data-toggle="dropdown" aria-expanded="true">
                                    <i class="fa fa-shopping-cart"></i>
                                    <span>panier</span>
                                    <div class="qty">3</div>
                                </a>

                                <div class="cart-dropdown">
                                    <div class="cart-list">
                                        <div class="product-widget">
                                            <div class="product-img">
                                                <img src="/img/product01.png" alt="image 1">
                                            </div>
                                            <div class="product-body">
                                                <h3 class="product-name"><a href="#">le nom du produit va ici</a></h3>
                                                <h4 class="product-Prix"><span class="qty">1x</span>980.00FCFA</h4>
                                            </div>
                                            <button class="delete"><i class="fa fa-close"></i></button>
                                        </div>

                                        <div class="product-widget">
                                            <div class="product-img">
                                                <img src="/img/product02.png" alt="image 2">
                                            </div>
                                            <div class="product-body">
                                                <h3 class="product-name"><a href="#">le nom du produit va ici</a></h3>
                                                <h4 class="product-Prix"><span class="qty">3x</span>980.00FCFA</h4>
                                            </div>
                                            <button class="delete"><i class="fa fa-close"></i></button>
                                        </div>
                                    </div>
                                    <div class="cart-summary">
                                        <small>3 article(s) sélectionnés</small>
                                        <h5>TOTAL: 2940.00FCFA</h5>
                                    </div>
                                    <div class="cart-btns">
                                        <a href="#">Voir le panier</a>
                                        <a href="#">Vérifier <i class="fa fa-arrow-circle-right"></i></a>
                                    </div>
                                </div>
                            </div>
                            <!-- /Cart -->

                            <!-- Menu Toogle -->
                            <div class="menu-toggle">
                                <a href="#">
                                    <i class="fa fa-bars"></i>
                                    <span>Menu</span>
                                </a>
                            </div>
                            <!-- /Menu Toogle -->
                        </div>
                    </div>
                    <!-- /ACCOUNT -->
                </div>
                <!-- row -->
            </div>
            <!-- container -->
        </div>
        <!-- /MAIN HEADER -->
    </header>
    <!-- /HEADER -->

    <!-- NAVIGATION -->
    <nav id="navigation">
        <!-- container -->
        <div class="container">
            <!-- responsive-nav -->
            <div id="responsive-nav">
                <!-- NAV -->
                <ul class="main-nav nav navbar-nav">
                    <li class="active"><a href="#">Acceuil</a></li>
                    <li><a href="#">Offres spéciales</a></li>
                    <li><a href="#">Catégories</a></li>
                    <li><a href="#">Ordinateurs portables</a></li>
                    <li><a href="#">Smartphones</a></li>
                    <li><a href="#">Caméras</a></li>
                    <li><a href="#">Accessoires</a></li>
                </ul>
                <!-- /NAV -->
            </div>
            <!-- /responsive-nav -->
        </div>
        <!-- /container -->
    </nav>
    <!-- /NAVIGATION -->

    <!-- BREADCRUMB -->
    <!-- <div id="breadcrumb" class="section"> -->
    <!-- container -->
    <!-- <div class="container"> -->
    <!-- row -->
    <!-- <div class="row">
                <div class="col-md-12">
                    <ul class="breadcrumb-tree">
                        <li><a href="#">A</a></li>
                        <li><a href="#">Toutes les catégories</a></li>
                        <li><a href="#">Accessoires</a></li>
                        <li class="active">Headphones (227,490 Results)</li>
                    </ul>
                </div>
            </div> -->
    <!-- /row -->
    <!-- </div> -->
    <!-- /container -->
    <!-- </div> -->
    <!-- /BREADCRUMB -->

    <!-- SECTION -->
    <div class="section">
        <!-- container -->
        <div class="container">
            <!-- row -->
            <div class="row">
                <!-- ASIDE -->
                <div id="aside" class="col-md-3">
                    <!-- aside Widget -->
                    <div class="aside">
                        <h3 class="aside-title">Catégories</h3>
                        <div class="checkbox-filter">

                            <div class="input-checkbox">
                                <input type="checkbox" id="Catégorie-1">
                                <label for="Catégorie-1">
                                    <span></span>
                                    Ordinateurs portables
                                    <small>(120)</small>
                                </label>
                            </div>

                            <div class="input-checkbox">
                                <input type="checkbox" id="Catégorie-2">
                                <label for="Catégorie-2">
                                    <span></span>
                                    Smartphones
                                    <small>(740)</small>
                                </label>
                            </div>

                            <div class="input-checkbox">
                                <input type="checkbox" id="Catégorie-3">
                                <label for="Catégorie-3">
                                    <span></span>
                                    Caméras
                                    <small>(1450)</small>
                                </label>
                            </div>

                            <div class="input-checkbox">
                                <input type="checkbox" id="Catégorie-4">
                                <label for="Catégorie-4">
                                    <span></span>
                                    Accessoires
                                    <small>(578)</small>
                                </label>
                            </div>

                            <div class="input-checkbox">
                                <input type="checkbox" id="Catégorie-5">
                                <label for="Catégorie-5">
                                    <span></span>
                                    Ordinateurs portables
                                    <small>(120)</small>
                                </label>
                            </div>

                            <div class="input-checkbox">
                                <input type="checkbox" id="Catégorie-6">
                                <label for="Catégorie-6">
                                    <span></span>
                                    Smartphones
                                    <small>(740)</small>
                                </label>
                            </div>
                        </div>
                    </div>
                    <!-- /aside Widget -->

                    <!-- aside Widget -->
                    <div class="aside">
                        <h3 class="aside-title">Prix</h3>
                        <div class="Prix-filter">
                            <div id="Prix-slider"></div>
                            <div class="input-number Prix-min">
                                <input id="Prix-min" type="number">
                                <span class="qty-up">+</span>
                                <span class="qty-down">-</span>
                            </div>
                            <span>-</span>
                            <div class="input-number Prix-max">
                                <input id="Prix-max" type="number">
                                <span class="qty-up">+</span>
                                <span class="qty-down">-</span>
                            </div>
                        </div>
                    </div>
                    <!-- /aside Widget -->

                    <!-- aside Widget -->
                    <div class="aside">
                        <h3 class="aside-title">Marque</h3>
                        <div class="checkbox-filter">
                            <div class="input-checkbox">
                                <input type="checkbox" id="Marque-1">
                                <label for="Marque-1">
                                    <span></span>
                                    SAMSUNG
                                    <small>(578)</small>
                                </label>
                            </div>
                            <div class="input-checkbox">
                                <input type="checkbox" id="Marque-2">
                                <label for="Marque-2">
                                    <span></span>
                                    LG
                                    <small>(125)</small>
                                </label>
                            </div>
                            <div class="input-checkbox">
                                <input type="checkbox" id="Marque-3">
                                <label for="Marque-3">
                                    <span></span>
                                    SONY
                                    <small>(755)</small>
                                </label>
                            </div>
                            <div class="input-checkbox">
                                <input type="checkbox" id="Marque-4">
                                <label for="Marque-4">
                                    <span></span>
                                    SAMSUNG
                                    <small>(578)</small>
                                </label>
                            </div>
                            <div class="input-checkbox">
                                <input type="checkbox" id="Marque-5">
                                <label for="Marque-5">
                                    <span></span>
                                    LG
                                    <small>(125)</small>
                                </label>
                            </div>
                            <div class="input-checkbox">
                                <input type="checkbox" id="Marque-6">
                                <label for="Marque-6">
                                    <span></span>
                                    SONY
                                    <small>(755)</small>
                                </label>
                            </div>
                        </div>
                    </div>
                    <!-- /aside Widget -->

                    <!-- aside Widget -->
                    <div class="aside">
                        <h3 class="aside-title">Meilleures ventes</h3>
                        <div class="product-widget">
                            <div class="product-img">
                                <img src="/img/product01.png" alt="">
                            </div>
                            <div class="product-body">
                                <p class="product-Catégorie">Catégorie</p>
                                <h3 class="product-name"><a href="#">Lorem ipsum</a></h3>
                                <h4 class="product-Prix">980.00FCFA <del class="product-old-Prix">990.00FCFA</del>
                                </h4>
                            </div>
                        </div>

                        <div class="product-widget">
                            <div class="product-img">
                                <img src="/img/product02.png" alt="">
                            </div>
                            <div class="product-body">
                                <p class="product-Catégorie">Catégorie</p>
                                <h3 class="product-name"><a href="#">Lorem ipsum</a></h3>
                                <h4 class="product-Prix">980.00FCFA <del class="product-old-Prix">990.00FCFA</del>
                                </h4>
                            </div>
                        </div>

                        <div class="product-widget">
                            <div class="product-img">
                                <img src="/img/product03.png" alt="">
                            </div>
                            <div class="product-body">
                                <p class="product-Catégorie">Catégorie</p>
                                <h3 class="product-name"><a href="#">Lorem ipsum</a></h3>
                                <h4 class="product-Prix">980.00FCFA <del class="product-old-Prix">990.00FCFA</del>
                                </h4>
                            </div>
                        </div>
                    </div>
                    <!-- /aside Widget -->
                </div>
                <!-- /ASIDE -->

                <!-- STORE -->
                <div id="store" class="col-md-9">
                    <!-- store top filter -->
                    <div class="store-filter clearfix">
                        <div class="store-sort">
                            <label>
                                Trier par:
                                <select class="input-select">
                                    <option value="0">Populaire</option>
                                    <option value="1">Position</option>
                                </select>
                            </label>

                            <label>
                                Afficher:
                                <select class="input-select">
                                    <option value="0">20</option>
                                    <option value="1">50</option>
                                </select>
                            </label>
                        </div>
                        <ul class="store-grid">
                            <li class="active"><i class="fa fa-th"></i></li>
                            <li><a href="#"><i class="fa fa-th-list"></i></a></li>
                        </ul>
                    </div>
                    <!-- /store top filter -->

                    <!-- store products -->
                    <div class="row">
                        <!-- product -->
                        <div class="col-md-4 col-xs-6">
                            <div class="product">
                                <div class="product-img">
                                    <img src="/img/product01.png" alt="">
                                    <div class="product-label">
                                        <span class="sale">-30%</span>
                                        <span class="new">Nouveau</span>
                                    </div>
                                </div>
                                <div class="product-body">
                                    <p class="product-Catégorie">Catégorie</p>
                                    <h3 class="product-name"><a href="#">Lorem ipsum</a></h3>
                                    <h4 class="product-Prix">980.00FCFA <del class="product-old-Prix">990.00FCFA</del>
                                    </h4>
                                    <div class="product-rating">
                                        <i class="fa fa-star"></i>
                                        <i class="fa fa-star"></i>
                                        <i class="fa fa-star"></i>
                                        <i class="fa fa-star"></i>
                                        <i class="fa fa-star"></i>
                                    </div>
                                    <div class="product-btns">
                                        <button class="add-to-Favoris"><i class="fa fa-heart-o"></i><span
                                                class="tooltipp">Ajouter au favoris</span></button>
                                        <button class="add-to-compare"><i class="fa fa-exchange"></i><span
                                                class="tooltipp">ajouter pour comparer</span></button>
                                        <!-- <button class="quick-view"><i class="fa fa-eye"></i><span class="tooltipp">Cliquer pour
                                                voir</span></button> -->
                                        <button class="quick-view"><a href="/product"><i class="fa fa-eye"></i></a><span
                                                class="tooltipp">Cliquer pour
                                                voir</span></button>
                                    </div>
                                </div>
                                <div class="add-to-cart">
                                    <button class="add-to-cart-btn"><i class="fa fa-shopping-cart"></i>Ajouter au
                                        panier</button>
                                </div>
                            </div>
                        </div>
                        <!-- /product -->

                        <!-- product -->
                        <div class="col-md-4 col-xs-6">
                            <div class="product">
                                <div class="product-img">
                                    <img src="/img/product02.png" alt="">
                                    <div class="product-label">
                                        <span class="new">Nouveau</span>
                                    </div>
                                </div>
                                <div class="product-body">
                                    <p class="product-Catégorie">Catégorie</p>
                                    <h3 class="product-name"><a href="#">Lorem ipsum</a></h3>
                                    <h4 class="product-Prix">980.00FCFA <del class="product-old-Prix">990.00FCFA</del>
                                    </h4>
                                    <div class="product-rating">
                                        <i class="fa fa-star"></i>
                                        <i class="fa fa-star"></i>
                                        <i class="fa fa-star"></i>
                                        <i class="fa fa-star"></i>
                                        <i class="fa fa-star-o"></i>
                                    </div>
                                    <div class="product-btns">
                                        <button class="add-to-Favoris"><i class="fa fa-heart-o"></i><span
                                                class="tooltipp">Ajouter au favoris</span></button>
                                        <button class="add-to-compare"><i class="fa fa-exchange"></i><span
                                                class="tooltipp">ajouter pour comparer</span></button>
                                        <button class="quick-view"><i class="fa fa-eye"></i><span
                                                class="tooltipp">Cliquer pour
                                                voir</span></button>
                                    </div>
                                </div>
                                <div class="add-to-cart">
                                    <button class="add-to-cart-btn"><i class="fa fa-shopping-cart"></i>Ajouter au
                                        panier</button>
                                </div>
                            </div>
                        </div>
                        <!-- /product -->

                        <div class="clearfix visible-sm visible-xs"></div>

                        <!-- product -->
                        <div class="col-md-4 col-xs-6">
                            <div class="product">
                                <div class="product-img">
                                    <img src="/img/product03.png" alt="">
                                </div>
                                <div class="product-body">
                                    <p class="product-Catégorie">Catégorie</p>
                                    <h3 class="product-name"><a href="#">Lorem ipsum</a></h3>
                                    <h4 class="product-Prix">980.00FCFA <del class="product-old-Prix">990.00FCFA</del>
                                    </h4>
                                    <div class="product-rating">
                                    </div>
                                    <div class="product-btns">
                                        <button class="add-to-Favoris"><i class="fa fa-heart-o"></i><span
                                                class="tooltipp">Ajouter au favoris</span></button>
                                        <button class="add-to-compare"><i class="fa fa-exchange"></i><span
                                                class="tooltipp">ajouter pour comparer</span></button>
                                        <button class="quick-view"><i class="fa fa-eye"></i><span
                                                class="tooltipp">Cliquer pour
                                                voir</span></button>
                                    </div>
                                </div>
                                <div class="add-to-cart">
                                    <button class="add-to-cart-btn"><i class="fa fa-shopping-cart"></i>Ajouter au
                                        panier</button>
                                </div>
                            </div>
                        </div>
                        <!-- /product -->

                        <div class="clearfix visible-lg visible-md"></div>

                        <!-- product -->
                        <div class="col-md-4 col-xs-6">
                            <div class="product">
                                <div class="product-img">
                                    <img src="/img/product04.png" alt="">
                                </div>
                                <div class="product-body">
                                    <p class="product-Catégorie">Catégorie</p>
                                    <h3 class="product-name"><a href="#">Lorem ipsum</a></h3>
                                    <h4 class="product-Prix">980.00FCFA <del class="product-old-Prix">990.00FCFA</del>
                                    </h4>
                                    <div class="product-rating">
                                    </div>
                                    <div class="product-btns">
                                        <button class="add-to-Favoris"><i class="fa fa-heart-o"></i><span
                                                class="tooltipp">Ajouter au favoris</span></button>
                                        <button class="add-to-compare"><i class="fa fa-exchange"></i><span
                                                class="tooltipp">ajouter pour comparer</span></button>
                                        <button class="quick-view"><i class="fa fa-eye"></i><span
                                                class="tooltipp">Cliquer pour
                                                voir</span></button>
                                    </div>
                                </div>
                                <div class="add-to-cart">
                                    <button class="add-to-cart-btn"><i class="fa fa-shopping-cart"></i>Ajouter au
                                        panier</button>
                                </div>
                            </div>
                        </div>
                        <!-- /product -->

                        <div class="clearfix visible-sm visible-xs"></div>

                        <!-- product -->
                        <div class="col-md-4 col-xs-6">
                            <div class="product">
                                <div class="product-img">
                                    <img src="/img/product05.png" alt="">
                                </div>
                                <div class="product-body">
                                    <p class="product-Catégorie">Catégorie</p>
                                    <h3 class="product-name"><a href="#">Lorem ipsum</a></h3>
                                    <h4 class="product-Prix">980.00FCFA <del class="product-old-Prix">990.00FCFA</del>
                                    </h4>
                                    <div class="product-rating">
                                    </div>
                                    <div class="product-btns">
                                        <button class="add-to-Favoris"><i class="fa fa-heart-o"></i><span
                                                class="tooltipp">Ajouter au favoris</span></button>
                                        <button class="add-to-compare"><i class="fa fa-exchange"></i><span
                                                class="tooltipp">ajouter pour comparer</span></button>
                                        <button class="quick-view"><i class="fa fa-eye"></i><span
                                                class="tooltipp">Cliquer pour
                                                voir</span></button>
                                    </div>
                                </div>
                                <div class="add-to-cart">
                                    <button class="add-to-cart-btn"><i class="fa fa-shopping-cart"></i>Ajouter au
                                        panier</button>
                                </div>
                            </div>
                        </div>
                        <!-- /product -->

                        <!-- product -->
                        <div class="col-md-4 col-xs-6">
                            <div class="product">
                                <div class="product-img">
                                    <img src="/img/product06.png" alt="">
                                </div>
                                <div class="product-body">
                                    <p class="product-Catégorie">Catégorie</p>
                                    <h3 class="product-name"><a href="#">Lorem ipsum</a></h3>
                                    <h4 class="product-Prix">980.00FCFA <del class="product-old-Prix">990.00FCFA</del>
                                    </h4>
                                    <div class="product-rating">
                                        <i class="fa fa-star"></i>
                                        <i class="fa fa-star"></i>
                                        <i class="fa fa-star"></i>
                                        <i class="fa fa-star"></i>
                                        <i class="fa fa-star-o"></i>
                                    </div>
                                    <div class="product-btns">
                                        <button class="add-to-Favoris"><i class="fa fa-heart-o"></i><span
                                                class="tooltipp">Ajouter au favoris</span></button>
                                        <button class="add-to-compare"><i class="fa fa-exchange"></i><span
                                                class="tooltipp">ajouter pour comparer</span></button>
                                        <button class="quick-view"><i class="fa fa-eye"></i><span
                                                class="tooltipp">Cliquer pour
                                                voir</span></button>
                                    </div>
                                </div>
                                <div class="add-to-cart">
                                    <button class="add-to-cart-btn"><i class="fa fa-shopping-cart"></i>Ajouter au
                                        panier</button>
                                </div>
                            </div>
                        </div>
                        <!-- /product -->

                        <div class="clearfix visible-lg visible-md visible-sm visible-xs"></div>

                        <!-- product -->
                        <div class="col-md-4 col-xs-6">
                            <div class="product">
                                <div class="product-img">
                                    <img src="/img/product07.png" alt="">
                                </div>
                                <div class="product-body">
                                    <p class="product-Catégorie">Catégorie</p>
                                    <h3 class="product-name"><a href="#">Lorem ipsum</a></h3>
                                    <h4 class="product-Prix">980.00FCFA <del class="product-old-Prix">990.00FCFA</del>
                                    </h4>
                                    <div class="product-rating">
                                        <i class="fa fa-star"></i>
                                        <i class="fa fa-star"></i>
                                        <i class="fa fa-star"></i>
                                        <i class="fa fa-star"></i>
                                        <i class="fa fa-star"></i>
                                    </div>
                                    <div class="product-btns">
                                        <button class="add-to-Favoris"><i class="fa fa-heart-o"></i><span
                                                class="tooltipp">Ajouter au favoris</span></button>
                                        <button class="add-to-compare"><i class="fa fa-exchange"></i><span
                                                class="tooltipp">ajouter pour comparer</span></button>
                                        <button class="quick-view"><i class="fa fa-eye"></i><span
                                                class="tooltipp">Cliquer pour
                                                voir</span></button>
                                    </div>
                                </div>
                                <div class="add-to-cart">
                                    <button class="add-to-cart-btn"><i class="fa fa-shopping-cart"></i>Ajouter au
                                        panier</button>
                                </div>
                            </div>
                        </div>
                        <!-- /product -->

                        <!-- product -->
                        <div class="col-md-4 col-xs-6">
                            <div class="product">
                                <div class="product-img">
                                    <img src="/img/product08.png" alt="">
                                </div>
                                <div class="product-body">
                                    <p class="product-Catégorie">Catégorie</p>
                                    <h3 class="product-name"><a href="#">Lorem ipsum</a></h3>
                                    <h4 class="product-Prix">980.00FCFA <del class="product-old-Prix">990.00FCFA</del>
                                    </h4>
                                    <div class="product-rating">
                                    </div>
                                    <div class="product-btns">
                                        <button class="add-to-Favoris"><i class="fa fa-heart-o"></i><span
                                                class="tooltipp">Ajouter au favoris</span></button>
                                        <button class="add-to-compare"><i class="fa fa-exchange"></i><span
                                                class="tooltipp">ajouter pour comparer</span></button>
                                        <button class="quick-view"><i class="fa fa-eye"></i><span
                                                class="tooltipp">Cliquer pour
                                                voir</span></button>
                                    </div>
                                </div>
                                <div class="add-to-cart">
                                    <button class="add-to-cart-btn"><i class="fa fa-shopping-cart"></i>Ajouter au
                                        panier</button>
                                </div>
                            </div>
                        </div>
                        <!-- /product -->

                        <div class="clearfix visible-sm visible-xs"></div>

                        <!-- product -->
                        <div class="col-md-4 col-xs-6">
                            <div class="product">
                                <div class="product-img">
                                    <img src="/img/product09.png" alt="">
                                </div>
                                <div class="product-body">
                                    <p class="product-Catégorie">Catégorie</p>
                                    <h3 class="product-name"><a href="#">Lorem ipsum</a></h3>
                                    <h4 class="product-Prix">980.00FCFA <del class="product-old-Prix">990.00FCFA</del>
                                    </h4>
                                    <div class="product-rating">
                                    </div>
                                    <div class="product-btns">
                                        <button class="add-to-Favoris"><i class="fa fa-heart-o"></i><span
                                                class="tooltipp">Ajouter au favoris</span></button>
                                        <button class="add-to-compare"><i class="fa fa-exchange"></i><span
                                                class="tooltipp">ajouter pour comparer</span></button>
                                        <button class="quick-view"><i class="fa fa-eye"></i><span
                                                class="tooltipp">Cliquer pour
                                                voir</span></button>
                                    </div>
                                </div>
                                <div class="add-to-cart">
                                    <button class="add-to-cart-btn"><i class="fa fa-shopping-cart"></i>Ajouter au
                                        panier</button>
                                </div>
                            </div>
                        </div>
                        <!-- /product -->
                    </div>
                    <!-- /store products -->

                    <!-- store bottom filter -->
                    <div class="store-filter clearfix">
                        <span class="store-qty">Affichage de 20 à 100 produits</span>
                        <ul class="store-pagination">
                            <li class="active">1</li>
                            <li><a href="#">2</a></li>
                            <li><a href="#">3</a></li>
                            <li><a href="#">4</a></li>
                            <li><a href="#"><i class="fa fa-angle-right"></i></a></li>
                        </ul>
                    </div>
                    <!-- /store bottom filter -->
                </div>
                <!-- /STORE -->
            </div>
            <!-- /row -->
        </div>
        <!-- /container -->
    </div>
    <!-- /SECTION -->

    <!-- NEWSLETTER -->
    <div id="newsletter" class="section">
        <!-- container -->
        <div class="container">
            <!-- row -->
            <div class="row">
                <div class="col-md-12">
                    <div class="newsletter">
                        <p>Inscrivez-vous au <strong>NEWSLETTER</strong></p>
                        <form>
                            <input class="input" type="email" placeholder="Entrez votre e-mail">
                            <button class="newsletter-btn"><i class="fa fa-envelope"></i> S'abonner</button>
                        </form>
                        <ul class="newsletter-follow">
                            <li>
                                <a href="#"><i class="fa fa-facebook"></i></a>
                            </li>
                            <li>
                                <a href="#"><i class="fa fa-twitter"></i></a>
                            </li>
                            <li>
                                <a href="#"><i class="fa fa-instagram"></i></a>
                            </li>
                            <li>
                                <a href="#"><i class="fa fa-pinterest"></i></a>
                            </li>
                        </ul>
                    </div>
                </div>
            </div>
            <!-- /row -->
        </div>
        <!-- /container -->
    </div>
    <!-- /NEWSLETTER -->

    <!-- FOOTER -->
    <footer id="footer">
        <!-- top footer -->
        <div class="section">
            <!-- container -->
            <div class="container">
                <!-- row -->
                <div class="row">
                    <div class="col-md-3 col-xs-6">
                        <div class="footer">
                            <h3 class="footer-title">À propos de nous</h3>
                            <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                                incididunt ut.</p>
                            <ul class="footer-links">
                                <li><a href="#"><i class="fa fa-map-marker"></i>1734 Cotonou Littoral, Bénin</a></li>
                                <li><a href="#"><i class="fa fa-phone"></i> +0229-01-00-00-00-00</a></li>
                                <li><a href="#"><i class="fa fa-envelope-o"></i>email@email.com</a></li>
                            </ul>
                        </div>
                    </div>

                    <div class="col-md-3 col-xs-6">
                        <div class="footer">
                            <h3 class="footer-title">Catégories</h3>
                            <ul class="footer-links">
                                <li><a href="#">Offres spéciales</a></li>
                                <li><a href="#">Ordinateurs portables</a></li>
                                <li><a href="#">Smartphones</a></li>
                                <li><a href="#">Caméras</a></li>
                                <li><a href="#">Accessoires</a></li>
                            </ul>
                        </div>
                    </div>

                    <div class="clearfix visible-xs"></div>

                    <div class="col-md-3 col-xs-6">
                        <div class="footer">
                            <h3 class="footer-title">Information</h3>
                            <ul class="footer-links">
                                <li><a href="#">À propos de nous</a></li>
                                <li><a href="#">Contactez-nous</a></li>
                                <li><a href="#">Politique de confidentialité</a></li>
                                <li><a href="#">Commandes et retours</a></li>
                                <li><a href="#">Conditions générales</a></li>
                            </ul>
                        </div>
                    </div>

                    <div class="col-md-3 col-xs-6">
                        <div class="footer">
                            <h3 class="footer-title">Service</h3>
                            <ul class="footer-links">
                                <li><a href="#">Mon compte</a></li>
                                <li><a href="#">Voir le panier</a></li>
                                <li><a href="#">Favoris</a></li>
                                <li><a href="#">Suivre ma commande</a></li>
                                <li><a href="#">Aide</a></li>
                            </ul>
                        </div>
                    </div>
                </div>
                <!-- /row -->
            </div>
            <!-- /container -->
        </div>
        <!-- /top footer -->

        <!-- bottom footer -->
        <div id="bottom-footer" class="section">
            <div class="container">
                <!-- row -->
                <div class="row">
                    <div class="col-md-12 text-center">
                        <ul class="footer-payments">
                            <li><a href="#"><i class="fa fa-cc-visa"></i></a></li>
                            <li><a href="#"><i class="fa fa-credit-card"></i></a></li>
                            <li><a href="#"><i class="fa fa-cc-paypal"></i></a></li>
                            <li><a href="#"><i class="fa fa-cc-mastercard"></i></a></li>
                            <li><a href="#"><i class="fa fa-cc-discover"></i></a></li>
                            <li><a href="#"><i class="fa fa-cc-amex"></i></a></li>
                        </ul>

                    </div>
                </div>
                <!-- /row -->
            </div>
            <!-- /container -->
        </div>
        <!-- /bottom footer -->
    </footer>
    <!-- /FOOTER -->
</template>

<style scoped></style>

<script setup></script>