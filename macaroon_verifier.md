* [Description](#description)
* [Data Types](#types)
* [Function Index](#index)
* [Function Details](#functions)

This module contains operations for verifying macaroons.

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




### <a name="type-auth_error">auth_error()</a> ###


<pre><code>
auth_error() = {unverified_caveat, Caveat::binary()} | {bad_signature_for_macaroon, MacaroonId::binary()} | {failed_to_decrypt_caveat, CaveatId::binary()} | {no_discharge_macaroon_for_caveat, CaveatId::binary()}
</code></pre>




### <a name="type-predicate">predicate()</a> ###


<pre><code>
predicate() = fun((binary()) -&gt; boolean())
</code></pre>




### <a name="type-verifier">verifier()</a> ###


__abstract datatype__: `verifier()`

<a name="index"></a>

## Function Index ##


<table width="100%" border="1" cellspacing="0" cellpadding="2" summary="function index"><tr><td valign="top"><a href="#create-0">create/0</a></td><td>
Creates a new verifier.</td></tr><tr><td valign="top"><a href="#satisfy_exact-2">satisfy_exact/2</a></td><td>
Returns a new verifier that additionally accepts given exact caveat.</td></tr><tr><td valign="top"><a href="#satisfy_general-2">satisfy_general/2</a></td><td>
Returns a new verifier that uses an additional predicate function to verify
caveats.</td></tr><tr><td valign="top"><a href="#verify-3">verify/3</a></td><td>Equivalent to <a href="#verify-4"><tt>verify(Verifier, Macaroon, Key, [])</tt></a>.</td></tr><tr><td valign="top"><a href="#verify-4">verify/4</a></td><td>
Verifies a macaroon using given discharge macaroons and preconfigured
verifier.</td></tr></table>


<a name="functions"></a>

## Function Details ##

<a name="create-0"></a>

### create/0 ###

<pre><code>
create() -&gt; <a href="#type-verifier">verifier()</a>
</code></pre>
<br />

Creates a new verifier.

<a name="satisfy_exact-2"></a>

### satisfy_exact/2 ###

<pre><code>
satisfy_exact(Verifier::<a href="#type-verifier">verifier()</a>, Predicate::iodata()) -&gt; <a href="#type-verifier">verifier()</a>
</code></pre>
<br />

Returns a new verifier that additionally accepts given exact caveat.

<a name="satisfy_general-2"></a>

### satisfy_general/2 ###

<pre><code>
satisfy_general(Verifier::<a href="#type-verifier">verifier()</a>, Predicate::<a href="#type-predicate">predicate()</a>) -&gt; <a href="#type-verifier">verifier()</a>
</code></pre>
<br />

Returns a new verifier that uses an additional predicate function to verify
caveats.

<a name="verify-3"></a>

### verify/3 ###

<pre><code>
verify(Verifier::<a href="#type-verifier">verifier()</a>, Macaroon::<a href="macaroon.md#type-macaroon">macaroon:macaroon()</a>, Key::iodata()) -&gt; ok | {error, <a href="#type-auth_error">auth_error()</a>}
</code></pre>
<br />

Equivalent to [`verify(Verifier, Macaroon, Key, [])`](#verify-4).

<a name="verify-4"></a>

### verify/4 ###

<pre><code>
verify(Verifier::<a href="#type-verifier">verifier()</a>, Macaroon::<a href="macaroon.md#type-macaroon">macaroon:macaroon()</a>, Key::iodata(), DischargeMacaroons::[<a href="macaroon.md#type-macaroon">macaroon:macaroon()</a>]) -&gt; ok | {error, <a href="#type-auth_error">auth_error()</a>}
</code></pre>
<br />

Verifies a macaroon using given discharge macaroons and preconfigured
verifier.
