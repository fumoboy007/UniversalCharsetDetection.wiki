# CharacterEncodingDetector

Detects the character encoding of a sequence of bytes.

``` swift
public final class CharacterEncodingDetector
```

## Initializers

## init()

``` swift
public init()
```

## Methods

## analyzeNextChunk(\_:)

Analyzes the next chunk of bytes in the sequence.

``` swift
public func analyzeNextChunk<T: DataProtocol>(_ data: T) -> Bool
```

If the operation fails, you may call `finish()` to get a best-effort detection result.

> Precondition: After `finish()` is called, `reset()` must be called before a new analysis can performed.

  - Parameter data: The next chunk of bytes in the sequence.

### Returns

Whether the operation was successful. The operation may fail, for example, if there is no more available memory.

## detectCharacterEncoding(ofDataFromFileDescriptor:on:completionQueue:completionHandler:)

Detects the character encoding of a file.

``` swift
@discardableResult public static func detectCharacterEncoding(ofDataFromFileDescriptor fileDescriptor: Int32, on queue: DispatchQueue, completionQueue: DispatchQueue, completionHandler: @escaping (_ characterEncoding: String?) -> Void) -> () -> Void
```

> Attention: This method may modify the file offset of the file descriptor.

  - Parameter fileDescriptor: The file descriptor of the target file. The file descriptor does not need to be seekable.

<!-- end list -->

  - Parameter queue: The dispatch queue on which to perform the analysis.

<!-- end list -->

  - Parameter completionQueue: The dispatch queue on which to call the completion handler.

<!-- end list -->

  - Parameter completionHandler: The closure to call after the potentially-asynchronous operation is finished.

<!-- end list -->

  - Parameter characterEncoding: The `iconv`-compatible identifier of the detected character encoding, or
    `nil` if detection failed.

### Returns

A closure to cancel the operation. The completion handler will still be called even if the operation is canceled.

## detectCharacterEncoding(ofFileAt:on:completionQueue:completionHandler:)

Detects the character encoding of a file.

``` swift
@discardableResult public static func detectCharacterEncoding(ofFileAt fileURL: URL, on queue: DispatchQueue, completionQueue: DispatchQueue, completionHandler: @escaping (_ characterEncoding: String?) -> Void) throws -> () -> Void
```

  - Parameter fileURL: The URL of the target file. The file does not need to be seekable.

<!-- end list -->

  - Parameter queue: The dispatch queue on which to perform the analysis.

<!-- end list -->

  - Parameter completionQueue: The dispatch queue on which to call the completion handler.

<!-- end list -->

  - Parameter completionHandler: The closure to call after the potentially-asynchronous operation is finished.

<!-- end list -->

  - Parameter characterEncoding: The `iconv`-compatible identifier of the detected character encoding, or
    `nil` if detection failed.

### Throws

An error if the file could not be opened.

### Returns

A closure to cancel the operation. The completion handler will still be called even if the operation is canceled.

## finish()

Finishes the analysis and returns the detection result.

``` swift
public func finish() -> String?
```

In order to get the most accurate result, call this method only after feeding all the bytes in
the sequence to the detector.

> Precondition: After this method is called, `reset()` must be called before a new analysis can performed.

### Returns

The `iconv`-compatible identifier of the detected character encoding, or `nil` if detection failed.

## reset()

Resets the detector so that it can analyze a new sequence of bytes.

``` swift
public func reset()
```
