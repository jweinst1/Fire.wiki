## Intro

The `Fire` programming language is based off the concept of streams and data flowing through streams. However, the way a stream is implemented in `Fire` is unique, and allows an infinite number of data types and data operations to be used and performed, respectively. More importantly, the values in the stream represent the state itself, so streams can be easily saved to files and reloaded to be used later.

## Data Types, Data States

A `Stream` in Fire is a sequence of binary data, represented as a typeless, void pointer. The sequence of 8-bit numbers or bytes has no defined format, it's format is determined by a pattern of what's called "data markers". For example, take the following array of bytes

```
[255, 1, 0, 0]
```

In one sense, these all represent one data type, a 4 byte or 32 bit integer, equating to the value of `256`. However, we could also read them individually, as 4 separate 8 bit integers. Or even two 16-bit integers, often referred to as a `short` in some languages.

Reading data in this fashion allows homogenous, static typing. We can only read repititive sequences of the same type. In order to expand this limitation and facilitate dynamic typing, the data must be prefixed and/or postfixed.

### Markers and Regions

```
[1, 7, 0, 0, 0]
 ^  ^data
 marker
```

In the above area of bytes, a `marker` byte is put before 4 data bytes, what the marker byte does is tells us that the next 4 bytes should be treated as some type, say in this case its an unsigned 32 bit integer. Now lets add some data,

```
[1, 7, 0, 0, 0, 2, 66]
 ^  ^data       ^   ^data
 marker         marker
```

This stream has an additional marker and data region, except it's only 1 byte long instead of 4. The `2` marker specifies that the following byte in the stream should be treated as a character, a type often known as `char`.

So in order to iterate or read this stream, we would take the following steps.

> 1. Read the first byte.
> 
> 2. If 1, read next 4 bytes as unsigned 32 bit integer and skip 4 bytes.
> 
> 3. Read a byte.
> 4. If 2, read next byte as char and skip 1 byte.


### Data Sizing

Based off this model of data reading, when one wants to operate or iterate the stream, each data type that is read has some pre-known size. Yet, `Fire`'s stream can also hold dynamically sized data typed. In this approach, the size of the data is stored after the type marker, and changed, if needed, during mapping or over writing of the stream.

```
[4, 4, 0, 54, 32, 32, 41]
 ^marker
    ^size  ^data
```

In this stream, the first byte, `4`, is the data marker, the next two bytes represent the size of a 16-bit integer, and the next 4 bytes are all members of the data type's region. Here, the size 4 means 4 characters, but it could be interpreted differently for different type markers.