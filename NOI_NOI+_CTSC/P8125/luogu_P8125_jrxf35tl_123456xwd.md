我们称被影响导致造反为被感染。

设 $t_i\le T$ 的点为关键点，其余的为普通点。

我们考虑预处理出来一个数组 $L_i$，表示对于普通点 $i$，他会被哪一个关键点感染（取其中最大的那个），这一步可以用单调栈预处理。

然后我们考虑以下，若在 $L_i$ 后面搞一个床垫，那么 $\forall j>i,L_j\le L_i$，他都不会被感染了。

那么我们如何选择在哪些 $L_i$ 后面搞床垫呢？

我们考虑对于每个点 $i$，将其向着最小的满足上面的 $j$ 连接一条边，使 $i$ 为 $j$ 这样子我们就建立出来一个森林，然后取每个点就可以使得其和其祖先不可能被感染，这个 $j$ 也可也用单调栈求。 

由于我们想要最大化不被感染的，重链剖分一下，求最长的 $D$ 条链即可。

但这样子会不会出现一个 $k$，使得 $k>j$ 且 $L_j<L_k<L_i$ 呢，这样子就会导致漏算。

可以证明是没有这样的 $k$ 的，若有，则意味着 $t_{L_k}+k-L_k<t_{L_j}+k-L_j，t_{L_j}+j-L_j<t_{L_k}+j-L_j$，不等式的各项都 $>0$，则有 $t_{L_k}+k-L_k+t_{L_j}+j-L_j<t_{L_j}+k-L_j+t_{L_k}+j-L_j\to 0<0$，显然不可能。

那么我们上面的做法就算正确的。

```c++
#include<bits/stdc++.h>
#define ull unsigned long long
#define int long long
#define p_b push_back
#define m_p make_pair
#define pii pair<int,int>
#define fi first
#define se second
#define ls k<<1
#define rs k<<1|1
#define mid ((l+r)>>1)
#define gcd __gcd
#define lowbit(x) (x&(-x))
using namespace std;
int rd(){
    int x=0,f=1; char ch=getchar();
    for(;ch<'0'||ch>'9';ch=getchar())if (ch=='-') f=-1;
    for(;ch>='0'&&ch<='9';ch=getchar())x=(x<<1)+(x<<3)+(ch^48);
    return x*f;
}
void write(int x){
    if(x>9) write(x/10);
    putchar('0'+x%10);
}
const int N=2e6+5,INF=0x3f3f3f3f3f3f3f3f;

int t[N],T,D,n;
vector<int> G[N],vec;

int son[N],mx[N],deep[N];
bool vis[N],b[N];
void dfs(int u,int fa){
    mx[u]=deep[u]=deep[fa]+1;
    for(auto v : G[u]){
        if(v==fa) continue;
        dfs(v,u);
        mx[u]=max(mx[u],mx[v]);
        if(mx[v]>mx[son[u]]) son[u]=v;
    }
}
void DFS(int u,int len){
    vis[u]=1;
    if(!son[u]){
        vec.p_b(len);
        return;
    }
    DFS(son[u],len+1);
    for(auto v : G[u]){
        if(!vis[v]) DFS(v,1);
    }
}
stack<int> q;
int a[N],L[N];
signed main(){
    n=rd(),D=rd(),T=rd();
    for(int i=1;i<=n;i++) a[i]=rd();
    for(int i=1;i<=n;i++){
        if(a[i]<=T){
            while(!q.empty()&&a[q.top()]+i-q.top()>=a[i]) q.pop();
            q.push(i);
        }
        else{
            while(!q.empty()&&a[q.top()]+i-q.top()>T) q.pop();
            if(!q.empty()) L[i]=q.top();
        }
    }
    while(!q.empty())q.pop();
    for(int i=n;i>=1;i--){
        if(!L[i]) continue;
        while(!q.empty()&&L[q.top()]>L[i]) q.pop();
        if(!q.empty()) G[q.top()].p_b(i),b[i]=1;
        q.push(i);
    }
    int ans=0;
    for(int i=1;i<=n;i++){
        if(a[i]<=T) continue;
        if(!L[i])ans++;
        else if(!b[i]){
            dfs(i,0);
            DFS(i,1);
        }
    }
    sort(vec.begin(),vec.end());reverse(vec.begin(),vec.end());
    for(int i=0;i<min(D,(int)vec.size());i++) ans+=vec[i];
    printf("%lld\n",n-ans);
    return 0;
}
```
