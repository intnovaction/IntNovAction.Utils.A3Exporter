# IntNovAction.Utils.A3Exporter
[![NuGet](https://img.shields.io/nuget/v/IntNovAction.A3Exporter.svg)](https://www.nuget.org/packages/IntNovAction.A3Exporter)
[![Descargas NuGet](https://img.shields.io/nuget/dt/IntNovAction.A3Exporter.svg)](https://www.nuget.org/packages/IntNovAction.A3Exporter)
[![CI](https://github.com/IntNovAction/IntNovAction.Utils.A3Exporter/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/IntNovAction/IntNovAction.Utils.A3Exporter/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/IntNovAction/IntNovAction.Utils.A3Exporter/blob/master/LICENSE)

Utilidad para extraer las líneas utilizadas en el fichero de A3 para facturas y cuentas de proveedores.
Actualmente utiliza la V5 del formato de exportación de A3.

## Instalación
El paquete está publicado en [NuGet](https://www.nuget.org/packages/IntNovAction.A3Exporter):

```bash
dotnet add package IntNovAction.A3Exporter
```

La librería tiene como destino .NET Standard 2.0, por lo que puede usarse desde .NET Framework 4.6.1 o superior, .NET Core 2.0 o superior y .NET 5 o posteriores.

## Uso
```c#
var exporter = new A3Exporter();
var results = exporter.ExportarFactura(factura);
var strResult = exporter.ExportarCuentaProveedor(cuentaProveedor);
```

## Exportar factura
Para exportar una factura se ha de configurar la entidad Factura, a la que se le añaden a su vez entidades de tipo LineaFactura. Los cálculos de importes, número de línea de factura, etc. se hacen automáticamente al ir añadiendo las líneas a la factura.
El exportador devuelve como resultado una lista de cadenas que corresponden con las líneas que hay que introducir en el fichero de A3 para contabilizar esa factura.

```c#
var factura = new Factura("2017/1002")
{
    CodigoEmpresa = 135,
    Fecha = new DateTime(2017, 4, 26),
    Cuenta = "430010370000",
    DescripcionCuenta = "Test Nombre cuenta",
    TipoFactura = TipoFactura.Ventas,
    DescripcionApunte = "Factura: 2017/1002",
    Importe = 4867.23M
};

var linea1 = new LineaFactura
{
    CodigoEmpresa = 135,
    Fecha = new DateTime(2017, 4, 26),
    Cuenta = "705100020000",
    DescripcionCuenta = "SERVICIOS JURIDICOS TEST",
    TipoImporte = TipoImporteFactura.Cargo,
    DescripcionApunte = "(HN)Factura: 2017/1002",
    BaseImponible = 4022.5M,
    PorcentajeIVA = 21,
    TipoImpreso = TipoImpreso.Impreso_347
};

factura.AddLineaFactura(linea1);
var exporter = new A3Exporter();
var results = exporter.ExportarFactura(factura);
```

## Exportar datos de proveedor
Para exportar los datos de proveedor se ha de configurar la entidad CuentaProveedor.
El exportador devuelve la cadena correspondiente a la línea que hay que introducir en el fichero de A3 para que añada/modifique los datos del proveedor.

```c#
var cuentaProveedor = new CuentaProveedor
{
    CodigoEmpresa = 135,
    Fecha = new DateTime(2017, 01, 01),
    Cuenta = "430010010000",
    DescripcionCuenta = "DESCRIPCION CUENTA PROVEED",
    ActualizarSaldoInicial = false,
    NIF = "B12x52671",
    ViaPublica = "Direaccion test 132, plaza 123",
    Municipio = "MUNIC",
    CodigoPostal = "32619",
    Provincia = "Ourense",
    Telefono = "988888888",
    Fax = "988777777"
};

var exporter = new A3Exporter();
var strResult = exporter.ExportarCuentaProveedor(cuentaProveedor);            
```

## Contribuir
Las contribuciones son bienvenidas. Abre un *issue* para comentar el error o la mejora, o envía directamente un *pull request* contra la rama `master`. Antes de enviarlo, comprueba que la solución compila y que todos los tests pasan:

```bash
dotnet build
dotnet test
```

## Licencia
Copyright (c) 2017-2026 IntNovAction Global Systems SRL.

Este proyecto se distribuye bajo la licencia MIT. Consulta el fichero [LICENSE](https://github.com/IntNovAction/IntNovAction.Utils.A3Exporter/blob/master/LICENSE) para más detalles.
