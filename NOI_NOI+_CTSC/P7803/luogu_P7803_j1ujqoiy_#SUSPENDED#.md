[题目传送门](https://www.luogu.com.cn/problem/P7803)。

## 思路

对于三个字符 $c_1,c_2,c_3$（字符集为 $\{\mathtt{J,O,I}\}$），若 $c_3$ 是由 $c_1,c_2$ 组合而成，钦定 $\mathtt{J}$ 的值为 $1$，$\mathtt{O}$ 的值为 $2$，$\mathtt{I}$ 的值为 $3$，容易发现 $c_1+c_2+c_3\equiv 0\pmod 3$。

最终得到的串一定能被 $a$ 个 $S_1$，$b$ 个 $S_2$，$c$ 个 $S_3$ 组成，而我们知道 $3a\equiv 0\pmod 3$，那么 $a,b,c$ 的取值范围仅在 $\{0,1,2\}$ 之间，也就是最多能产生的 $27$ 个不同的串。

那么我们直接暴力生成串，求出每个串的哈希值，然后用线段树维护 $T$ 的哈希值即可。

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;

const int Maxn=2e5+7;

const int Mod=998244353;
const int bas=23;

int n,Q;
string S1,S2,S3,T;
ll Sm[Maxn];
ll pw[Maxn];
ll hsS[Maxn];

inline char Getth(char x,char y){
    if(x==y) return x;
    return 'J'+'O'+'I'-x-y;
}
inline string Turn(string a,string b){
    string z;
    for(int i=0;i<n;i++)
        z+=Getth(a[i],b[i]);
    return z;
}
map<string,bool>mp;

string lst[Maxn];

struct TREE{
    int l,r,len;
    ll hsh;
    char tag;
}tree[Maxn<<2];

inline void pushup(int node){
    tree[node].hsh=(tree[node<<1].hsh+tree[node<<1|1].hsh*pw[tree[node<<1].len]%Mod)%Mod;
}
void buildtree(int node,int l,int r){
    tree[node].l=l;
    tree[node].r=r;
    tree[node].len=r-l+1;
    tree[node].tag=0;
    if(l==r){
        tree[node].hsh=T[l-1];
        return ;
    }
    int mid=l+r>>1;
    buildtree(node<<1,l,mid);
    buildtree(node<<1|1,mid+1,r);
    pushup(node);
} 

inline void spread(int node,char c){
    tree[node].hsh=Sm[tree[node].len-1]*(ll)c%Mod;
    tree[node].tag=c;
}
inline void pushdown(int node){
    if(tree[node].tag==0) return ;
    spread(node<<1,tree[node].tag);
    spread(node<<1|1,tree[node].tag);
    tree[node].tag=0;
}
void modify(int node,int l,int r,char c){
    if(tree[node].l>=l and tree[node].r<=r){
        spread(node,c);
        return ;
    }
    pushdown(node);
    int mid=tree[node].l+tree[node].r>>1;
    if(l<=mid) modify(node<<1,l,r,c);
    if(r>mid) modify(node<<1|1,l,r,c);
    pushup(node);
}
ll query(int node,int l,int r){
    if(tree[node].l>=l and tree[node].r<=r) return tree[node].hsh;
    pushdown(node);
    int mid=tree[node].l+tree[node].r>>1;
    ll hs=0;
    if(r>mid) hs=query(node<<1|1,l,r);
    if(l<=mid) hs=(hs*pw[tree[node<<1].len]%Mod+query(node<<1,l,r));
    return hs; 
}
inline ll geths(string s){
    ll hs=0;
    for(int i=n-1;~i;i--) hs=(hs*bas%Mod+s[i])%Mod;
    return hs;
}

int main(){
    scanf("%d",&n);
    cin>>S1>>S2>>S3;

    lst[0]=S1,lst[1]=S2,lst[2]=S3;
    mp[S1]=mp[S2]=mp[S3]=1;
    int l=2;
    for(int i=1;i<=l;i++){
    	cout<<lst[i]<<endl;
        for(int j=0;j<i;j++){
            string pp=Turn(lst[i],lst[j]);
            if(!mp.count(pp)) mp[pp]=1,lst[++l]=pp;
        }
    }
    int cp=0;
    for(auto i:mp){
        string s=i.first;
        hsS[++cp]=geths(s);
    }
    ll prd=1;
    for(int i=0;i<=n;i++){
        Sm[i]=((i-1>=0?Sm[i-1]:0)+prd)%Mod;
        pw[i]=prd;
        prd=prd*bas%Mod;
    }
    

    scanf("%d",&Q);
    cin>>T;
    buildtree(1,1,n);
    ll hs=geths(T);

    bool flg=0;
    for(int i=1;i<=cp;i++){
        if(hsS[i]==hs) flg=1;
    }
    if(flg) puts("Yes");
    else puts("No");

    while(Q--){
        int l,r;char c;
        scanf("%d%d",&l,&r);
        cin>>c;
        modify(1,l,r,c);
        hs=query(1,1,n);
        bool tag=0;
        for(int i=1;i<=cp;i++) if(hs==hsS[i]) tag=1;
        if(tag) puts("Yes");
        else puts("No");
    }    
    return 0;
}
```
