# 🧝 Chuleta de funciones · Salvar la Navidad

| Función | Qué hace | Parámetros clave |
|---|---|---|
| `df.shape` | (filas, columnas) | — |
| `df.dtypes` | tipo de cada columna | — |
| `df.isna().sum()` | ausentes de verdad por columna | ojo: «N/A» disfrazado no cuenta |
| `df.duplicated()` | marca filas repetidas | `subset` = columnas a comparar; `keep=False` marca todas |
| `df.drop_duplicates()` | quita duplicados | `subset` = qué define «la misma fila»; `keep='first'/'last'` = cuál se conserva |
| `serie.replace({...})` | sustituye valores | diccionario valor viejo → nuevo; centinelas a `np.nan` |
| `serie.fillna(v)` | rellena ausentes | solo con valor defendible y marcado |
| `df.dropna()` | borra filas con ausentes | peligroso: la entrega existe aunque falte un dato |
| `serie.str.strip()` | quita espacios extremos | — |
| `serie.str.lower()` | minúsculas para comparar | — |
| `serie.map(dic)` | traduce con diccionario | clave comparable → forma bonita |
| `pd.to_numeric(s, errors='coerce')` | texto a número | `errors='coerce'`: lo imposible se vuelve NaN |
| `pd.to_datetime(s, format='mixed', dayfirst=True, errors='coerce')` | texto a fecha | `format='mixed'` varios formatos; `dayfirst` día primero; imposible → NaT |
| `assert condición` | control de calidad | detiene todo si no se cumple |
| `pista(mision, nivel)` | pista del taller | misión 1-7, nivel 1 idea / 2 función |
