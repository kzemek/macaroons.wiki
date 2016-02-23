* [Description](#description)
* [Data Types](#types)
* [Function Index](#index)
* [Function Details](#functions)

This module contains operations for manipulating and inspecting macaroons.

Copyright (c) (C) 2015, Konrad Zemek <konrad.zemek@gmail.com>
All rights reserved.
Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice,
this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
this list of conditions and the following disclaimer in the documentation
and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its
contributors may be used to endorse or promote products derived from this
software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE
LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR
CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
POSSIBILITY OF SUCH DAMAGE.

__Authors:__ Konrad Zemek.

<a name="types"></a>

## Data Types ##




### <a name="type-macaroon">macaroon()</a> ###


<pre><code>
macaroon() = #macaroon{}
</code></pre>

<a name="index"></a>

## Function Index ##


<table width="100%" border="1" cellspacing="0" cellpadding="2" summary="function index"><tr><td valign="top"><a href="#add_first_party_caveat-2">add_first_party_caveat/2</a></td><td>
Returns a new macaroon with new first-party caveat.</td></tr><tr><td valign="top"><a href="#add_third_party_caveat-4">add_third_party_caveat/4</a></td><td>
Returns a new macaroon with new third-party caveat.</td></tr><tr><td valign="top"><a href="#create-3">create/3</a></td><td>
Creates a macaroon with set location (hint), key (secret) and id (public)
attributes.</td></tr><tr><td valign="top"><a href="#deserialize-1">deserialize/1</a></td><td>
Deserializes a macaroon from base64url-encoded binary.</td></tr><tr><td valign="top"><a href="#identifier-1">identifier/1</a></td><td>
Returns macaroon's identifier (public) attribute.</td></tr><tr><td valign="top"><a href="#inspect-1">inspect/1</a></td><td>
Returns a human-readable binary that describes the macaroon.</td></tr><tr><td valign="top"><a href="#location-1">location/1</a></td><td>
Returns macaroon's location (hint) attribute.</td></tr><tr><td valign="top"><a href="#prepare_for_request-2">prepare_for_request/2</a></td><td>
Returns a new discharge macaroon bounded to the parent macaroon.</td></tr><tr><td valign="top"><a href="#serialize-1">serialize/1</a></td><td>
Serializes the macaroon into base64url-encoded binary.</td></tr><tr><td valign="top"><a href="#signature-1">signature/1</a></td><td>
Returns macaroon's signature.</td></tr><tr><td valign="top"><a href="#suggested_secret_length-0">suggested_secret_length/0</a></td><td>
Returns the ideal length of secret key used for creating macaroons.</td></tr><tr><td valign="top"><a href="#third_party_caveats-1">third_party_caveats/1</a></td><td>
Returns a list of third-party caveats of the macaroon.</td></tr></table>


<a name="functions"></a>

## Function Details ##

<a name="add_first_party_caveat-2"></a>

### add_first_party_caveat/2 ###

<pre><code>
add_first_party_caveat(Macaroon::<a href="#type-macaroon">macaroon()</a>, Caveat::iodata()) -&gt; <a href="#type-macaroon">macaroon()</a>
</code></pre>
<br />

Returns a new macaroon with new first-party caveat.

<a name="add_third_party_caveat-4"></a>

### add_third_party_caveat/4 ###

<pre><code>
add_third_party_caveat(Macaroon::<a href="#type-macaroon">macaroon()</a>, Location::iodata(), Key::iodata(), Id::iodata()) -&gt; <a href="#type-macaroon">macaroon()</a>
</code></pre>
<br />

Returns a new macaroon with new third-party caveat.
The caveat is built from given location (hint), key (secret) and id (public)
attributes.

<a name="create-3"></a>

### create/3 ###

<pre><code>
create(Location::iodata(), Key::iodata(), Id::iodata()) -&gt; <a href="#type-macaroon">macaroon()</a>
</code></pre>
<br />

Creates a macaroon with set location (hint), key (secret) and id (public)
attributes.

<a name="deserialize-1"></a>

### deserialize/1 ###

<pre><code>
deserialize(Data::iodata()) -&gt; {ok, <a href="#type-macaroon">macaroon()</a>} | {error, macaroon_invalid}
</code></pre>
<br />

Deserializes a macaroon from base64url-encoded binary.
The serialized format must be compatible with libmacaroons reference
implementation.

<a name="identifier-1"></a>

### identifier/1 ###

<pre><code>
identifier(Macaroon::<a href="#type-macaroon">macaroon()</a>) -&gt; binary()
</code></pre>
<br />

Returns macaroon's identifier (public) attribute.

<a name="inspect-1"></a>

### inspect/1 ###

<pre><code>
inspect(Macaroon::<a href="#type-macaroon">macaroon()</a>) -&gt; binary()
</code></pre>
<br />

Returns a human-readable binary that describes the macaroon.
The function is only intended for debugging, and can for example be used
with `io:format("~s", [inspect(M)])`.

<a name="location-1"></a>

### location/1 ###

<pre><code>
location(Macaroon::<a href="#type-macaroon">macaroon()</a>) -&gt; binary()
</code></pre>
<br />

Returns macaroon's location (hint) attribute.

<a name="prepare_for_request-2"></a>

### prepare_for_request/2 ###

<pre><code>
prepare_for_request(Macaroon::<a href="#type-macaroon">macaroon()</a>, Dispatch::<a href="#type-macaroon">macaroon()</a>) -&gt; <a href="#type-macaroon">macaroon()</a>
</code></pre>
<br />

Returns a new discharge macaroon bounded to the parent macaroon.

<a name="serialize-1"></a>

### serialize/1 ###

<pre><code>
serialize(Macaroon::<a href="#type-macaroon">macaroon()</a>) -&gt; {ok, binary()} | {error, {too_long, term()}}
</code></pre>
<br />

Serializes the macaroon into base64url-encoded binary.
The serialized format is compatible with libmacaroons reference
implementation.

<a name="signature-1"></a>

### signature/1 ###

<pre><code>
signature(Macaroon::<a href="#type-macaroon">macaroon()</a>) -&gt; binary()
</code></pre>
<br />

Returns macaroon's signature.

<a name="suggested_secret_length-0"></a>

### suggested_secret_length/0 ###

<pre><code>
suggested_secret_length() -&gt; non_neg_integer()
</code></pre>
<br />

Returns the ideal length of secret key used for creating macaroons.

<a name="third_party_caveats-1"></a>

### third_party_caveats/1 ###

<pre><code>
third_party_caveats(Macaroon::<a href="#type-macaroon">macaroon()</a>) -&gt; [{Location::binary(), Id::binary}]
</code></pre>
<br />

Returns a list of third-party caveats of the macaroon.
Each caveat is represented as a {location (hint), id (public)} tuple.
