怎么题解区全是清一色的平衡树，来篇线段树的题解。

首先，这题有一个查询一段排名区间的操作，但其实就是多次查询单个排名的操作，直接拆开即可。

然后，由于得分高在前，得分相同较早上传的在前，所以我们可以把一个成绩看作一个得分和上传时间的数对，然后因为离线，就可以离散化了。

于是，就是一个单点修改，查询元素的排名，查询某个排名的元素。于是就可以直接用一棵单点修改，区间查询的线段树，查询某个排名的元素直接在线段树上二分即可。由于字符串长度不超过 $10$，$26^{10}$ 远小于 $10^{18}$，不需要字符串哈希，把字符串映射为 `long long` 的整数即可。

一些细节可以看代码，输入操作和离散化啥的还是比较复杂的。

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
int scnt,cnt;
string a[420005];
unordered_map<ll,int>mp;
pair<ll,int>rec[420005],lsh[420005];int lcnt;
map<pair<ll,int>,int>ls;
int id[420005],w[420005];
int ops[420005];
int opx[420005];
int nowv[420005];
ll toint(string s){
    ll ans=0;
    for(int i=0;i<s.size();i++)ans=ans*27+(s[i]-64);
    return ans;
}
struct node{
    int v,i;
}p[1050005];
void update(int k,int l,int r,int x,int v,int id){
    if(l==r){
        p[k].v+=v;
        if(id)p[k].i=id;
        return;
    }
    int mid=l+r>>1;
    if(x<=mid)update(k<<1,l,mid,x,v,id);
    else update(k<<1|1,mid+1,r,x,v,id);
    p[k].v=p[k<<1].v+p[k<<1|1].v;
}
int query(int k,int l,int r,int x,int y){
    if(l>=x&&r<=y)return p[k].v;
    int mid=l+r>>1,ans=0;
    if(x<=mid)ans+=query(k<<1,l,mid,x,y);
    if(y>mid)ans+=query(k<<1|1,mid+1,r,x,y);
    return ans;
}
int qkth(int k,int l,int r,int v){
    if(l==r)return p[k].i;
    int mid=l+r>>1;
    if(p[k<<1].v>=v)return qkth(k<<1,l,mid,v);
    else return qkth(k<<1|1,mid+1,r,v-p[k<<1].v);
}
int main(){
    ios::sync_with_stdio(0);cin.tie(0);
    int q;
    cin>>q;
    for(int i=1;i<=q;i++){
        char op;
        cin>>op;
        if(op=='+'){
            string s;
            cin>>s;
            ll t=toint(s);
            if(!mp[t])mp[t]=++scnt,a[scnt]=s;
            ops[i]=0,id[i]=mp[t];
            ll z;
            cin>>z;
            rec[i]={-z,i};
            lsh[++lcnt]=rec[i];
        }
        else{
            string s;
            cin>>s;
            if(isdigit(s[0])){
                ops[i]=2;
                int z=0;
                for(int i=0;i<s.size();i++)z=z*10+s[i]-48;
                opx[i]=z;
            }
            else{
                ops[i]=1;
                ll t=toint(s);
                int tt=mp[t];
                opx[i]=tt;
            }
        }
    }
    sort(lsh+1,lsh+lcnt+1);//时间互不相同不需要unique
    for(int i=1;i<=lcnt;i++)ls[lsh[i]]=i;
    for(int i=1;i<=q;i++)if(ops[i]==0)w[i]=ls[rec[i]];
    for(int i=1;i<=q;i++){
        if(ops[i]==0){
            if(nowv[id[i]])update(1,1,lcnt,nowv[id[i]],-1,0);
            update(1,1,lcnt,w[i],1,id[i]);
            nowv[id[i]]=w[i];
        }
        if(ops[i]==1){
            cout<<query(1,1,lcnt,1,nowv[opx[i]])<<'\n';
        }
        if(ops[i]==2){
            for(int j=opx[i];j<=min(opx[i]+9,p[1].v);j++){
                cout<<a[qkth(1,1,lcnt,j)]<<' ';
            }
            cout<<'\n';
        }
    }
}
```

不明白为什么线段树做那么好想一篇线段树的题解都没有。
