## 题目分析

注意有交而且不被包含的条件是限制一个端点范围之后求另一个端点的最值，这个可以线段树维护最值。

由于需要删除之前的一次操作，这个不能直接做，但是可以做撤销上一次操作这件事，所以可以线段树分治。

时间复杂度 $O(n+q\log n\log q)$。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int N=2e5+1,Inf=0x3f3f3f3f;
int n,q,tot,rt,totop,rtop,ans=1,endp[N];
pair<int,int>info[N];
stack<tuple<int,int,int,int,int> >st;
struct SegmentTreeNode{
    int l,r,ls,rs,minl,maxr;
    SegmentTreeNode(int l=0,int r=0):l(l),r(r),ls(0),rs(0),minl(Inf),maxr(-Inf){}
}f[N<<1];
void pushup(int cur){
    f[cur].minl=min(f[f[cur].ls].minl,f[f[cur].rs].minl),
    f[cur].maxr=max(f[f[cur].ls].maxr,f[f[cur].rs].maxr);
    return;
}
void build(int l,int r,int&cur){
    f[cur=(++tot)]=SegmentTreeNode(l,r);
    if(l==r)
        return;
    int mid=midpoint(l,r);
    build(l,mid,f[cur].ls),build(mid+1,r,f[cur].rs);
    return pushup(cur);
}
void modifyl(int pos,int val,int&cur){
    if(f[cur].l==f[cur].r){
        f[cur].maxr=val;
        return;
    }
    int mid=midpoint(f[cur].l,f[cur].r);
    if(pos<=mid)
        modifyl(pos,val,f[cur].ls);
    else
        modifyl(pos,val,f[cur].rs);
    return pushup(cur);
}
void modifyr(int pos,int val,int&cur){
    if(f[cur].l==f[cur].r){
        f[cur].minl=val;
        return;
    }
    int mid=midpoint(f[cur].l,f[cur].r);
    if(pos<=mid)
        modifyr(pos,val,f[cur].ls);
    else
        modifyr(pos,val,f[cur].rs);
    return pushup(cur);
}
int queryl(int l,int r,int&cur){
    if(l<=f[cur].l&&f[cur].r<=r)
        return f[cur].maxr;
    int mid=midpoint(f[cur].l,f[cur].r),ret=-Inf;
    if(l<=mid)
        ret=max(ret,queryl(l,r,f[cur].ls));
    if(mid<r)
        ret=max(ret,queryl(l,r,f[cur].rs));
    return ret;
}
int queryr(int l,int r,int&cur){
    if(l<=f[cur].l&&f[cur].r<=r)
        return f[cur].minl;
    int mid=midpoint(f[cur].l,f[cur].r),ret=Inf;
    if(l<=mid)
        ret=min(ret,queryr(l,r,f[cur].ls));
    if(mid<r)
        ret=min(ret,queryr(l,r,f[cur].rs));
    return ret;
}
void modify(int l,int r){
    int lst1=queryl(l,l,rt),lst2=queryr(r,r,rt);
    st.push(make_tuple(l,r,lst1,lst2,ans));
    if(l!=r&&(queryl(l+1,r,rt)>r||queryr(l,r-1,rt)<l))
        ans=0;
    return modifyl(l,max(lst1,r),rt),modifyr(r,min(lst2,l),rt);
}
void revoke(){
    auto[l,r,lstrptr,lstlptr,lstans]=st.top();
    st.pop();
    ans=lstans;
    return modifyl(l,lstrptr,rt),modifyr(r,lstlptr,rt);
}
struct SgtofOp{
    int l,r,ls,rs;
    vector<pair<int,int> >op;
    SgtofOp(int l=0,int r=0):l(l),r(r),ls(0),rs(0){
        op.clear();
    }
}tr[N<<1];
void buildop(int l,int r,int&cur){
    tr[cur=(++totop)]=SgtofOp(l,r);
    if(l==r)
        return;
    int mid=midpoint(l,r);
    return buildop(l,mid,tr[cur].ls),buildop(mid+1,r,tr[cur].rs);
}
void addop(int l,int r,pair<int,int>info,int cur){
    if(l<=tr[cur].l&&tr[cur].r<=r){
        tr[cur].op.push_back(info);
        return;
    }
    int mid=midpoint(tr[cur].l,tr[cur].r);
    if(l<=mid)
        addop(l,r,info,tr[cur].ls);
    if(mid<r)
        addop(l,r,info,tr[cur].rs);
    return;
}
void dfs(int cur){
    auto recover=[&]()->void{
        for(int i=tr[cur].op.size();i;i--)
            revoke();
        return;
    };
    for(auto[l,r]:tr[cur].op)
        modify(l,r);
    if(!ans){
        for(int i=tr[cur].l;i<=tr[cur].r;i++)
            println("nO");
        return recover();
    }
    if(tr[cur].l!=tr[cur].r)
        dfs(tr[cur].ls),dfs(tr[cur].rs);
    else
        println("yEs");
    return recover();
}
string program(){
    cin.tie(nullptr)->ios::sync_with_stdio(0);
    cin>>n>>q;
    for(int i=1,o,id,l,r;i<=q;i++){
        cin>>o;
        if(o==1){
            cin>>l>>r;
            info[i]={l,r},endp[i]=q;
        }
        else{
            cin>>id;
            endp[id]=i-1;
        }
    }
    build(1,n,rt),buildop(1,q,rtop);
    for(int i=1;i<=q;i++)
        if(endp[i])
            addop(i,endp[i],info[i],rtop);
    dfs(rtop);
    return"H17";
}
string H17=program();
int main(){
    return 0;
}
```
