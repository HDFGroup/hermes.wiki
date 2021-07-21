There are **four Hermes user primitives**: blobs, buckets, vBuckets, and
traits.

Blobs are finite uninterpreted byte sequences. Blobs are treated as
*atomic*, i.e., they can be manipulated only as a whole.

Buckets are *disjoint* collections of blobs.

vBuckets are "blob hubs," i.e., collections of links (spokes) to blobs
across buckets.

Traits decorate vBuckets and can be used to trigger certain actions and
transformations on blobs.

## Blob

A blob is a finite sequence of *uninterpreted bytes*. Its only attribute
is its length (number of bytes).

A blob is created through a PUT operation on a bucket during which the
caller assigns it a unique (in bucket scope) name.

A *copy* of a blob's byte stream can be retrieved via a GET operation on
the "hosting" bucket.

There is *no random access* to the bytes in a blob.

A blob cannot be associated with more than one bucket.

A blob can be linked to zero or more vBuckets.

## Bucket

A **bucket** is a collection of *named* blobs. It has a unique (per
Hermes instance) name and zero or more associated blobs.

Bucket handles are a *finite resource* and there is an upper limit to
the number of open buckets.

**Typical operations**

`bkt` - bucket, `name` - unicode string, `data`  - byte arrray, `ctx`  - context

<table>
<thead>
<tr class="header">
<th><p>Operation</p></th>
<th><p>Synopsis</p></th>
<th><p>Returns</p></th>
<th><p>Comment</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><tt>(CREATE name ctx)</tt></td>
<td><p>Creates bucket name in <tt>ctx</tt></p></td>
<td><p>Bucket handle or status</p></td>
<td></td>
</tr>
<tr class="even">
<td><tt>(OPEN name ctx)</tt></td>
<td><p>Opens bucket <tt>name</tt> in <tt>ctx</tt></p></td>
<td><p>Bucket handle or status</p></td>
<td></td>
</tr>
<tr class="odd">
<td><tt>(PUT bkt name data ctx)</tt></td>
<td><p>Creates a new blob <tt>name</tt> or overwrites an existing blob on <tt>bkt</tt> from <tt>data</tt> in <tt>ctx</tt></p></td>
<td><p>Status</p></td>
<td></td>
</tr>
<tr class="even">
<td><tt>(GET bkt name ctx)</tt></td>
<td><p>Retrieves a copy of the content of blob <tt>name</tt> on <tt>bkt</tt> as a byte array (in memory) in <tt>ctx</tt> </p></td>
<td><p>Status</p></td>
<td><p>Caller provides buffer</p></td>
</tr>
<tr class="odd">
<td><tt>(GETV bkt pred ctx)</tt></td>
<td><p>"Vectorized"  <tt>GET</tt> predicated by <tt>pred</tt>. <tt>ctx</tt> drives if single or multiple dest. buffers, or lazy version.</p></td>
<td><p>Status, iterator</p></td>
<td><p>Caller provides buffer</p></td>
</tr>
<tr class="even">
<td><tt>(DELETE bkt name ctx)</tt></td>
<td><p>Deletes blob <tt>name</tt> from <tt>bkt</tt>  in <tt>ctx</tt>, <tt>ctx</tt> controls error behavior.</p></td>
<td><p>Status</p></td>
<td><p>Maintain a linkage count on blobs. Defer dangling link removal to vBuckets.</p></td>
</tr>
<tr class="odd">
<td><tt>(TRANSFER bkt name bkt1 name1 ctx)</tt></td>
<td><p>Transfers blob <tt>name</tt> from <tt>bkt</tt> to <tt>bkt1</tt> as <tt>name</tt> in  <tt>ctx</tt></p></td>
<td><p>Status</p></td>
<td></td>
</tr>
<tr class="even">
<td><tt>(RENAME bkt old-name new-name ctx)</tt></td>
<td><p>Renames blob  <tt>old-name</tt> on <tt>bkt</tt> in <tt>ctx</tt> </p></td>
<td><p>Status</p></td>
<td></td>
</tr>
<tr class="odd">
<td><tt>(GET-BLOB-NAMES bkt pred ctx)</tt></td>
<td><p>Returns a list of blob names  filtered by <tt>pred</tt> in <tt>ctx</tt>.</p></td>
<td><p>List of strings or iterator</p></td>
<td></td>
</tr>
<tr class="even">
<td><tt>(GET-INFO bkt ctx)</tt></td>
<td><p>Returns bucket info at level-of-detail (LOD) in <tt>ctx</tt></p></td>
<td><p>Status</p></td>
<td></td>
</tr>
<tr class="odd">
<td><tt>(RENAME old-name new-name ctx)</tt></td>
<td><p>Renames bucket <tt>old-name</tt> in <tt>ctx</tt></p></td>
<td><p>Status</p></td>
<td></td>
</tr>
<tr class="even">
<td><tt>(CLOSE bkt ctx)</tt></td>
<td><p>Closes <tt>bkt</tt> along with all its associated resources (?) in <tt>ctx</tt>.</p></td>
<td><p>Status</p></td>
<td><p>Invalidates handle</p></td>
</tr>
<tr class="odd">
<td><tt>(DESTROY bkt ctx)</tt></td>
<td><p>Destroys <tt>bkt</tt> in <tt>ctx</tt>, <tt>ctx</tt> controls "aggressiveness"</p></td>
<td><p>Status</p></td>
<td></td>
</tr>
</tbody>
</table>

### Questions

  - What kind of metadata do we maintain for blobs?
  - What if any kind of state/status does a bucket have?
  - Can a bucket have traits?

## vBucket

A **vBucket** is a collection of links to blobs. It can be decorated
with zero or more traits.

The blobs linked to a vBucket can belong to different buckets.

To link (a second time) a previously linked blob has no effect.

**Typical operations**

\- vBucket,  - trait,  - blob,  - predicate,  - context

<table>
<thead>
<tr class="header">
<th><p>Operation</p></th>
<th><p>Synopsis</p></th>
<th><p>Returns</p></th>
<th><p>Comment</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><tt>(CREATE name ctx)</tt></td>
<td><p>Creates a vBucket <tt>name</tt> in <tt>ctx</tt> </p></td>
<td><p>vBucket handle or status</p></td>
<td></td>
</tr>
<tr class="even">
<td><tt>(LINK vbkt blob ctx)</tt></td>
<td><p>Links <tt>blob</tt> to <tt>vbkt</tt>  in <tt>ctx</tt> </p></td>
<td><p>Status</p></td>
<td></td>
</tr>
<tr class="odd">
<td><tt>(UNLINK vbkt blob ctx)</tt></td>
<td><p>Unlinks <tt>blob</tt> from <tt>vbkt</tt>  in <tt>ctx</tt></p></td>
<td><p>Status</p></td>
<td></td>
</tr>
<tr class="even">
<td><tt>(GET-LINKS vbkt pred ctx)</tt></td>
<td><p>Retrieves the subset of links satisfying <tt>pred</tt> in <tt>ctx</tt> </p></td>
<td><p>List of strings or iterator</p></td>
<td></td>
</tr>
<tr class="odd">
<td><tt>(ATTACH vbkt trt ctx)</tt></td>
<td><p>Attaches <tt>trt</tt> to <tt>vbkt</tt>  in <tt>ctx</tt> </p></td>
<td><p>Status</p></td>
<td></td>
</tr>
<tr class="even">
<td><tt>(DETACH vbkt trt ctx)</tt></td>
<td><p>Detaches <tt>trt</tt> from <tt>vbkt</tt>  in <tt>ctx</tt></p></td>
<td><p>Status</p></td>
<td></td>
</tr>
<tr class="odd">
<td><tt>(GET-TRAITS vbkt pred ctx)</tt></td>
<td><p>Retrieves the subset of attached traits satisfying <tt>pred</tt> in <tt>ctx</tt> </p></td>
<td><p>List of strings or iterator</p></td>
<td></td>
</tr>
<tr class="even">
<td><tt>(DELETE vbkt ctx)</tt></td>
<td><p>Deletes a vBucket in <tt>ctx</tt></p></td>
<td><p>Status</p></td>
<td><p>Decrements the links counts of blobs in buckets.</p></td>
</tr>
</tbody>
</table>

### Questions

  - What metadata do we maintain for links?
      - Creation order

## Trait

An **attribute specification** consists of a name (Unicode string) and a
type. A **trait schema** is a set of attribute specifications, where the
attribute names are unique in the scope of the trait schema.

    {
      <attribute spec1>,
      <attribute spec2>,
      ...,
      <attribute spec>
    }

A **trait** is a set of key/value pairs conforming to a trait schema,
i.e., the keys match the trait schema attribute names and the values are
of the type prescribed by the attribute specification.

*For brevity, we will always speak of 'attributes' and 'traits', and it
should be clear from the context whether it is an attribute
specification, an attribute, a trait or a trait schema.*

Specific traits, such as vBucket traits, have *required* and
*user-de*fined attributes , i.e.,

    {
      <required attributes>,
      <user-defined attributes>
    }

**Typical operations**

\- trait,  - value,  - name,  - context

<table>
<thead>
<tr class="header">
<th><p>Operation</p></th>
<th><p>Synopsis</p></th>
<th><p>Returns</p></th>
<th><p>Comment</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><tt>(CREATE name ctx)</tt></td>
<td><p>Creates a trait <tt>name</tt>  in <tt>ctx</tt></p></td>
<td><p>Trait handle or status</p></td>
<td></td>
</tr>
<tr class="even">
<td><tt>(GET trt name ctx)</tt></td>
<td><p>Retrieves the value of attribute <tt>name</tt>  in <tt>ctx</tt> </p></td>
<td><p>Value</p></td>
<td></td>
</tr>
<tr class="odd">
<td><tt>(SET trt name value ctx)</tt></td>
<td><p>Sets the value of attribute <tt>name</tt> of <tt>trt</tt> in <tt>ctx</tt> </p></td>
<td><p>Status</p></td>
<td></td>
</tr>
<tr class="even">
<td><tt>(DELETE trt ctx)</tt></td>
<td><p>Deletes a trait in <tt>ctx</tt> </p></td>
<td><p>Status</p></td>
<td><p>Deletion has no side-effects on vBuckets that have copies of this trait attached.</p></td>
</tr>
</tbody>
</table>

### vBucket trait

A **vBucket trait** has required attributes for handling events raised
by (de-)attaching a trait and (un-)link a blob:

    {
      "OnAttach" : (ON-ATTACH-CALLBACK vbkt trt ctx),  // trait attach (to vBucket) event handler
      "OnDetach" : (ON-DETACH-CALLBACK vbkt trt ctx),  // trait detach (from vBucket) event handler
      "OnLink" :   (ON-LINK-CALLBACK vbkt blob ctx),   // blob link (to vBucket) event handler
      "OnUnlink" : (ON-UNLINK-CALLBACK vbkt blob ctx), // blob unlink (from vBucket) event handler
      <user-defined attributes>
    }

Event handlers are executed in application processes.

The user-defined attributes contain trait specific metadata, e.g.,
compression level.

Linking the same blob twice has no effect. To re-execute the event
handler one must first unlink and then re-link.

### Questions

  - What guarantees do we make regarding the event handling? Atomicity?
    Transaction?
  - What potential conflicts are there and how do we resolve them?
