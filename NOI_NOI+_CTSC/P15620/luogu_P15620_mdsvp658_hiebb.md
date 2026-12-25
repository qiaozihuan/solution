官解为什么还带根号……

比较两个字符串字典序的常用做法：二分+哈希找出两个字符串的最长公共前缀，然后比较下一个位置的大小。

对于这道题，由于有修改，且哈希可合并，考虑对于每个串建一颗线段树，修改时把每棵线段树的对应区间线段树分裂出来。两棵线段树的大小判断就在线段树上二分。排完序后在对应线段树合并上去即可。

时空复杂度 $O(n\log n)$（认为 $n,m$ 同阶）。

注意本题要卡一下空间，开一个数组回收弃用的节点。实际跑起来堪比线性的平衡树。

:::success[code]
```cpp
#include <bits/stdc++.h>
#define ull unsigned long long
using namespace std;
const int N=1e5+5,base=7891,LG=150;
string s[3];
int n,m,rt1[3],rt2[3];
int ls[N*LG],rs[N*LG],siz[N*LG],tot;
int fre[N*30],ftop;
ull hsh[N*LG],pw[N];
int newnode(){
    int x;
    if(ftop) x=fre[--ftop];
    else x=++tot;
    ls[x]=rs[x]=siz[x]=0,hsh[x]=0;
    return x;
}
void freenode(int x){if(x)fre[ftop++]=x;}
void pushup(int k){siz[k]=siz[ls[k]]+siz[rs[k]],hsh[k]=hsh[ls[k]]*pw[siz[rs[k]]]+hsh[rs[k]];}
void split(int &k,int &t,int L,int R,int l,int r){
    if(!k){t=0;return ;}
    if(L>r||R<l) return ;
    t=newnode();
    if(l<=L&&R<=r){int old=k;ls[t]=ls[old],rs[t]=rs[old],siz[t]=siz[old],hsh[t]=hsh[old],k=0,freenode(old);return ;}
    int mid=(L+R)>>1;
    split(ls[k],ls[t],L,mid,l,r),split(rs[k],rs[t],mid+1,R,l,r);
    pushup(k),pushup(t);
}
void merge(int &k,int t){
    if(!k||!t){k+=t;return ;}
    merge(ls[k],ls[t]),merge(rs[k],rs[t]);
    pushup(k),freenode(t);
}
int diff(int x,int y,int L,int R){
    if(L==R) return hsh[x]==hsh[y]?R+1:R;
    int mid=(L+R)>>1;
    return hsh[ls[x]]!=hsh[ls[y]]?diff(ls[x],ls[y],L,mid):diff(rs[x],rs[y],mid+1,R);
}
int query(int k,int L,int R,int p){
    if(L==R) return hsh[k];
    int mid=(L+R)>>1;
    return p<=mid?query(ls[k],L,mid,p):query(rs[k],mid+1,R,p);
}
bool cmp(int a,int b){
    int p=diff(a,b,1,n);
    return p>n?0:query(a,1,n,p)<query(b,1,n,p);
}
void update(int l,int r){
    for(int i=0;i<3;i++) split(rt1[i],rt2[i],1,n,l,r);
    sort(rt2,rt2+3,cmp);
    for(int i=0;i<3;i++) merge(rt1[i],rt2[i]);
}
void build(string &s,int &k,int L,int R){
    k=newnode();
    if(L==R){siz[k]=1,hsh[k]=s[L];return ;}
    int mid=(L+R)>>1;
    build(s,ls[k],L,mid),build(s,rs[k],mid+1,R);
    pushup(k);
}
void init(){
    pw[0]=1;for(int i=1;i<=n;i++)pw[i]=pw[i-1]*base;
    for(int i=0;i<3;i++) cin>>s[i],s[i]=' '+s[i],build(s[i],rt1[i],1,n);
}
void output(int k,int L,int R){
    if(L==R){cout<<char(hsh[k]);return ;}
    int mid=(L+R)>>1;
    output(ls[k],L,mid),output(rs[k],mid+1,R);
}
void output(){for(int i=0;i<3;i++)output(rt1[i],1,n),cout<<'\n';}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>m;
    init();
    while(m--){
        int l,r;cin>>l>>r;
        update(l,r);
    }
    output();
    return 0;
}/*
*/
```
:::
