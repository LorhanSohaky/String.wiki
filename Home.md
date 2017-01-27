Welcome to the Dynamic String Wiki!

`String *string_new()`: Allocates a new String and returns it's pointer.

`String *string_new_with_text( const char *text )`: Allocates a new String, sets `text` for String and returns it's pointer.

`String *string_new_with_size( unsigned int size )`: Allocates a new String with `size` and returns it's pointer.

`bool string_copy_string( String *destination, const String *source )`: Copies the text of `source` to `destination`. Returns a boolean indicating if the operation was successful or not.

`bool string_copy_char_array( String *string, const char *text )`: Copies the `source` to `destination`. Returns a boolean indicating if the operation was successful or not.

`String *string_substring( String *string, int beginIndex, int endIndex )`: Returns a new string that is a substring of this string.

`bool string_sprint( String *string, const char *format, ... )`: Composes a string according to the format. Returns a boolean indicating if the operation was successful or not.

`bool string_concat_string( String *destination, const String *source )`: Concatenates the `source` to the end of `destination`.

`bool string_concat_char_array( String *destination, const char *source )`: Concatenates the `source` to the end of `destination`.

`bool string_replace_first( String *string, const char *regex, const char *replacement )`: Replaces the first occurence of the `regex` for `replacement`.

`bool string_replace_all( String *string, const char *regex, const char *replacement )`: Replaces each `regex` of the string with the `replacement`.

`bool string_is_equals( const String *string1, const String *string2 )`: Checks if Strings are equal.

`bool string_is_equals_by_locale( const String *string1, const String *string2 )`: Checks if Strings are equal by locale.

`int string_compare( const String *string1, const String *string2 )`: Compare strings, similar of `strcmp`.

`int string_compare_by_locale( const String *string1, const String *string2 )`: Compare strings by locale, similar of `strcmp`.

`char string_char_at( String *string, unsigned int index )`: Returns the char value at the specified index.

`bool string_set_text( String *string, const char *char_array )`: Sets `text` for String. Returns a boolean indicating if the operation was successful or not.

`char *string_get_text( const String *string )`: Gets the text of the String.

`int string_get_length( const String *string )`: Gets the length of the String.

`bool string_is_empty( const String *string )`: Checks if String is empty.

`void string_free( String **string )`: Releases the memory.

`bool string_resize( String *string )`: Reallocates the String according to the length of the text.
