首先如果没有与 $k$ 按位或这个条件就是 ST 表套线性基的板子，但是有这个条件就比较难搞，所以这里重点讲如何处理这个条件。

首先我们要知道，按位或和按位异或之间时**没有**分配律的，即 $a\operatorname{or} (b\operatorname{xor} c)\ne(a \operatorname{or} b)\operatorname{xor}(a \operatorname{or} c)$。举个反例，比如 $a=8,b=2,c=4$。

所以我们不能直接在线性基里插入 $k\operatorname{or} a_i$，怎么办呢？我们不妨从其贪心本质去考虑，设我们最终得到的总异或和为 $x$，首先如果 $k$ 的某一位为 $1$，那么 $x$ 的这一位我们不需要考虑，说白了这一位不在我们的贪心范围内，我们需要把这一位屏蔽掉避免干扰贪心选择。所以我们让 $x$ 与上按位取反后的 $k$，最后由于这些位置都变成 $0$ 了，我们还需要给最终结果再或上 $k$，这样就可以了。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int M=30;
const int maxn=1e4+5;
struct xxj{
    int a[M];
    void insert(int x){
        for(int i=M-1;i>=0;i--)
         if(x&(1<<i)){
             if(!a[i]) {a[i]=x;return ;}
             x^=a[i];
         }
    }
    void merge(xxj p){
        for(int i=M-1;i>=0;i--)
        if(p.a[i]) insert(p.a[i]);
    }
    int qmax(){
        int res=0;
        for(int i=M-1;i>=0;i--)
        if(!(res&(1<<i))) res^=a[i];
        return res;
    }
}ST[maxn][15];
int query(int l,int r){
    int k=log2(r-l+1);
    xxj ans;
    memset(ans.a,0,sizeof ans.a);
    ans.merge(ST[l][k]);
    ans.merge(ST[r-(1<<k)+1][k]);
    return ans.qmax();
}
void solve(){
    int n,q,k,x,y;cin>>n>>q>>k;
    for(int j=0;j<=log2(n);j++)
    for(int i=1;i+(1<<j)-1<=n;i++){
        memset(ST[i][j].a,0,sizeof ST[i][j].a);    
    }
    for(int i=1;i<=n;i++){
        cin>>x;ST[i][0].insert(x&(~k));
    }
    for(int j=1;j<=log2(n);j++)
    for(int i=1;i+(1<<j)-1<=n;i++){
        ST[i][j].merge(ST[i][j-1]);
        ST[i][j].merge(ST[i+(1<<j-1)][j-1]);
    }
    while(q--){
        cin>>x>>y;
        cout<<(k|query(x,y))<<"\n";
    }
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    int t;cin>>t;
    while(t--) solve();
    return 0;
}
```
