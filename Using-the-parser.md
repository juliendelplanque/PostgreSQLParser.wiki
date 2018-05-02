# Organisation
The implementation split the grammar and the Abstract Syntax Tree (AST) building. As a general rule, a class implementing the grammar of a SQL command is suffixed by `Grammar` and a class implementing an AST builder is suffixed by `ASTBuilder`.

## Grammars
You can find these classes in `PostgreSQL-Parser` package. Each SQL command should be implemented as a separated grammar class. However some grammar classes do not implement a SQL command. For example, `PSQLExpressionGrammar` implements the parser for PostgreSQL expression. It is used as a dependency by many other parser classes because expressions are basically everywhere in SQL commands.

Parsing an input string using a grammar class will return the input tokenized. You can use the grammar classes as follow:
```
PSQLExpressionGrammar parse: '42 + ''42''::int4'
```

## AST builders
You can find the classes representing the nodes of the AST in `PostgreSQL-AST` package. The classes implementing the AST builders are in `PostgreSQL-AST-Builder` package. AST builder classes are always inheriting from a grammar class.

Parsing an input string using a AST builder class will return an AST composed of instances of subclasses of `PSQLASTNode`. You can use the AST builder classes as follow:
```
PSQLExpressionASTBuilder parse: '42 + ''42''::int4'
```

To process the AST generated, one should implement a visitor. To do that, you need to subclass `PSQLASTVisitor` from `PostgreSQL-AST-Visitors` package and override methods corresponding to the AST nodes you need to process.

## Dependencies between grammars/AST builders
Some grammars/AST builders are using others grammars/AST builders to avoid code duplication. The following diagrams show these dependencies. To declare these dependencies, grammar classes implement `#dependencies` method in class-side.

![](https://www.planttext.com/plantuml/img/dPVBRjim44NNqLTebrKs-O0YiTCKHRDmOYTTCzOW5aoA0YdLTH__Ng4kQb6yCwDsPO0pXxnp-T3u9dOcTBspHTpNJMk2SUNMcXZBxyN5mcptRy7tJRNqreVoywxkgBYu3S4VJYCBEwGCYJvK5CP3FulYyZoZhHlgZYsLFdGxFrtgtZVTklv6vVLrKUpgYafoRNSi7RbN2l4qjAt3rb9nqhPQFpuidvxl7diAnm_3HCw4SIYGwUYbfaCUkoDB7J7W-wzje1Xht-In--3Tqfe-KXxxs4GA7JFf9peU1d_YoeGXQnHOsVPj-Cc9zQ1noqsttfb0LJw-yNjg1XV7OyzjPTXYNupjANBkRSoh1PN-TVrslLdqjQs8CHV6p_x2yDbY61wv3ED__8InaQKu_jjL65fwvwZfuXCv_uKooo4pCXx6JzwFGkX4brTNFzvn1q86m86K0N1IP03S8tZrz29uudoayOhdpFpYQaHwZRJiL4cscbgaH6H2XEHKH_OaQOO802DS8DBtGqbEXUV7KrCk4RaGAJltMyfETQSljgQPoyw-N58oiozSUgetXpND4f5_0JKYzrhAdcWViufvJ2vJ8avELy_VGsrQYS3EIKJkd9ITQa_kWoQRIKvdp5k2_yd40a170Ky_zx546EuKL0n_jLKCTpri11doRrpMhCnWfhqAj_uSxnKEgPCH90urWpEiap6-9fc3_PgCe9hWkPnHbC91TGe3TqbXK4bPqpsZ7851_oyKXDzJ0KAbm8bcbADmy5_D30xkaCB0iYRpw6Rp1Ey1Yo19yA6TiOh2iKuh77HQOL1Pqtiueo8UcIvmGqtLE_iB)