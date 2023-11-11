```java
package com.bloogefest.annotation;

/**
 * @since 1.0.0-RC1
 */
@Documented
@Target({ElementType.METHOD, ElementType.CONSTRUCTOR})
@Retention(RetentionPolicy.RUNTIME)
public @interface Contract ...
```
## Описание
Позволяет кратко описать метод или конструктор, в том числе их аргументы,
возвращаемое значение, поведение и воздействие на окружение.
## Спецификация
Данный раздел находится активной в разработке.
## Рекомендации по применению
Данный раздел находится активной в разработке.
## Примеры
#### 1. Класс-обёртка строки
```java
public final class Example {

    private final @NonNull String string;

    @Contract("!null ->; _ -> fail")
    public Example(final @NonNull String string) throws NullPointerException {
        this.string = Objects.requireNonNull(string);
    }

    @Contract("-> $!null")
    public @NonNull String string() {
        return string;
    }

}
```
#### 2. Класс-обёртка массива строк
```java
public final class Example {

    private final @NonNull String @NonNull [] strings;

    @Contract("[!null] ->; _ -> fail")
    public Example(final @NonNull String @NonNull [] strings) throws NullPointerException {
        for (final @NonNull String string : this.strings = Objects.requireNonNull(strings))
            Objects.requireNonNull(string);
    }

    @Contract("-> $[!null]")
    public @NonNull String @NonNull [] strings() {
        return strings;
    }

}
```