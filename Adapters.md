## GenericListAdapter
Will automatically parse your POJOs / POKOs into the RecyclerView Adapter hassle free. Does the work for you, reuse and customize as much as you want. Friendly for object related manipulation in lists, and the performance won't suffer

**Sample Usage**

```
// User here is a POJO / POKO
public class UserAdapter extends GenericListAdapter<User>

@Override
protected RecyclerView.ViewHolder setOnCreateViewHolder(ViewGroup parent, int viewType) {
    return new ViewHolder(LayoutInflater.from(mContext).inflate(R.layout.item_user, parent, false));
}

@Override
protected void setOnBindViewHolder(RecyclerView.ViewHolder holder, int position, final User item) { 
    // User can now be easily used e.g. item.getFirstName, item.getAge etc...
}
```

Don't forget to have your ```RecyclerView.ViewHolder```
