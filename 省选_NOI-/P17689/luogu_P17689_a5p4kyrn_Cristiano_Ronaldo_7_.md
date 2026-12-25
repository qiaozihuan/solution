首先我们考虑从某个点 $i$ 为起点的段的贡献。

通过 $\operatorname{gcd}$ 的性质可以知道，从 $a_i$ 变成 $1$ 最多只会修改 $\operatorname{log}$ 次，因此从 $i$ 到 $n$ 中把 $\operatorname{gcd}(i,i+1,...,x)$ 相同的处理成一段，最多只会有 $\operatorname{log}$ 段，我们只用从后往前扫一遍即可。

然后我们取出预处理好的每一段 $[l,r]$，记这一段的 $\operatorname{gcd}$ 为 $g$，然后考虑怎么求 $\operatorname{max}$ 的贡献，
记 $sum_i$ 表示左端点为 $i$，右端点为从 $i$ 到 $n$ 的和，可以直接用单调栈找到最后第一个比自己大的位置，然后转移即可。答案用差分一下就能 $\mathrm{O}(1)$ 查询了。

详细的细节就看代码了。

:::success[cpp]
```
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
const int N=2e5+10,P=1e9+7;
int st[N][21],k[N],a[N],nxt[N];
ll sum[N];
struct node{int g,l,len;};
vector<node> p[N];
int gcd(int a,int b){
    if(b==0) return a;
    return gcd(b,a%b);
}
int ask(int l,int r){
    int j=k[r-l+1];
    int x=st[l][j],y=st[r-(1<<j)+1][j];
    if(a[x]>=a[y]) return x;
    return y;
}
ll js(int l,int r){
    if(l>r) return 0;
    int x=ask(l,r);
    return (sum[l]-sum[x]+1ll*(r-x+1)*a[x]%P+P)%P;
}
int main() {
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    int n;cin>>n;
    for(int i=2;i<=n;i++) k[i]=k[i>>1]+1;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        st[i][0]=i;
    }
    for(int j=1;j<=20;j++){
        for(int i=1;i+(1<<j)-1<=n;i++){
            int x=st[i][j-1],y=st[i+(1<<(j-1))][j-1];
            if(a[x]>=a[y]) st[i][j]=x;
            else st[i][j]=y;
        }
    }
    stack<int> s;
    for(int i=n;i>=1;i--){
        while(!s.empty()&&a[s.top()]<a[i]) s.pop();
        if(s.empty()) nxt[i]=n+1;
        else nxt[i]=s.top();
        s.push(i);
        sum[i]=(1ll*(nxt[i]-i)*a[i]%P+sum[nxt[i]])%P;
    }
    vector<node> v,nv;
    for(int i=n;i>=1;i--){
        nv.clear();
        nv.push_back({a[i],i,1});
        for(node z:v){
            int ng=gcd(z.g,a[i]);
            if(nv.back().g==ng){
                nv.back().len+=z.len;
            }else{
                nv.push_back({ng,z.l,z.len});
            }
        }
        v.swap(nv);
        p[i]=v;
    }
    ll ans=0;
    for(int i=1;i<=n;i++){
        for(node z:p[i]){
            int g=z.g,l=z.l,len=z.len,r=l+len-1;
            (ans+=1ll*g*(js(i,r)-js(i,l-1)+P)%P)%=P;
        }
    }
    cout<<ans<<"\n";
    return 0;
}
```
:::
