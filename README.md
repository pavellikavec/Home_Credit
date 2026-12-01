Soutěž z kaggle vypsaná Home Credit International na predikci pravděpodobnosti splácení spotřebitelských úvěrů v Indii.
Z důvodu paměťového omezení lokálního počítače nejsou využity úplně všechny vstupní soubory, navíc některé mají k hlavní dimenzi jen 5% záznamů.

https://www.kaggle.com/competitions/home-credit-credit-risk-model-stability/overview

Input train_base has 1 048 575 cases, base table where target 0/1 is fullfiled for 47 994 cases, case_id is unique

Input train_static_cb_0 constains riskassesment_302T value in format x% - y% for 40 377 cases, contains 1 048 575 cases 

Another metric for default in table train_static_0_0 is actualdpdtolerance_344P - days past due with tolerance,
where 2 593 values is greater than 0, contains 1 003 757 cases
