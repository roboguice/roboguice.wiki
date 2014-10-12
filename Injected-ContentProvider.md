### Your First Injected ContentProvider

In the same way as **Robo*Activities**, **RoboContentProviders** will receive injections automatically from RoboGuice.  For convenience you will want to be able to inject the *authority URI*, which you can define in your module:

```java
public class ContentProvidersModule extends AbstractModule {
    @Override
    protected void configure() {
    }

    @Provides
    @Named("example_authority_uri")
    public Uri getExampleAuthorityUri() {
        return Uri.parse("content://com.example.data");
    }
}
```

Here is an example of an Android ContentProvider using RoboGuice injections :
```java
public class MyExampleContentProvider extends RoboContentProvider {

    @Inject
    @Named("example_authority_uri")
    private Uri contentUri;

    private UriMatcher uriMatcher = new UriMatcher(UriMatcher.NO_MATCH);

    @Override
    public boolean onCreate() {
        super.onCreate();
        uriMatcher.addURI(contentUri.getAuthority(), "foo/#", 0);
        return true;
    }

    @Override
    public Cursor query(Uri uri, String[] projection, String selection, String[] selectionArgs, String sortOrder) {
        switch (uriMatcher.match(uri)) {
            case 0:
                // Return results of your query
                return null;
            default:
                throw new IllegalStateException("could not resolve URI: " + uri);
        }

        return null;
    }

    @Override
    public String getType(Uri uri) {
        return null;
    }

    @Override
    public Uri insert(Uri uri, ContentValues values) {
        return null;
    }

    @Override
    public int delete(Uri uri, String selection, String[] selectionArgs) {
        return 0;
    }

    @Override
    public int update(Uri uri, ContentValues contentValues, String selection, String[] selectionArgs) {
        return 0;
    }
}
```

In your code you can then make a call to the content provider using the injected authority URI:

```java
public class ExampleActivity extends RoboFragmentActivity implements LoaderManager.LoaderCallbacks<Cursor> {

    @Inject
    @Named("example_authority_uri")
    private Uri contentUri;


    @Override
    public Loader<Cursor> onCreateLoader(int id, Bundle args) {
        return new CursorLoader(this, Uri.withAppendedPath(contentUri, "foo"), null, null, null, null);
    }

    @Override
    public void onLoadFinished(Loader<Cursor> loader, Cursor data) {
        getSupportLoaderManager().destroyLoader(1);
        // do something cool with the data!
    }

    @Override
    public void onLoaderReset(Loader<Cursor> loader) {
    }

    public void start() {
        getSupportLoaderManager().initLoader(1, null, this);
    }
}
```

Don't forget to register your content provider in the AndroidManifest.xml

```xml
        <provider
            android:authorities="com.example.data"
            android:name=".MyExampleContentProvider"
            android:exported="false" />
```