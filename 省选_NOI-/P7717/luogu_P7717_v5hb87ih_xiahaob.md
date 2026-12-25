## solution

直接将限制改成连边。具体而言，就是将 $x_i$ 向 $y_i$ 连一条值为 $z_i$ 的边。

然后发现，判断无解是容易的。对于一个连通块。钦定一个根。然后由它出发。计算到达每一个点的路径的异或和。那么意思就是说只要确定了根的值。那么这个连通块的值就全部确定了。

那么这个问题就可以抽象成现在有一些数。要求出有多少个数 $v\in[1,k]$ 跟这些数的异或和全部小于 $k$。

直接看最大值就行了。按位考虑。将这些边权异或和的值建一颗 trie 树。

计一个状态为 $(p,b,val)$。表示在 trie 树上 $p$ 这个点，当前在 $b$ 这一位，同时对于**一些数** $v$ 与 trie 树上的所有数在 $b$ 位之前的最大值为 $val$。考虑将这些数 $v$ 能否对答案产生贡献。

- $p$ 为叶子节点。如果 $val\le k$，返回 $1$，否则返回 $0$。
- $p$ 只有 $1$ 个儿子节点。判断 $val+2^{b}-1\le k$。如果小于等于，那么答案可以增加 $2^b$。因为可以后面可以随便乱填。在 $b$ 这位和当前这位的值相同的时候。递归到 $(son,b-1,val+2^b)$。否则递归到 $(son,b-1,val)$。

- 如果 $p$ 有两个儿子。那么说明这一位无论是什么。都会对最大值贡献 $2^{b}$。 递归到 $(lson,b-1,val+2^b)$ 以及 $(rson,b-1,val+2^b)$。

时间复杂度为 $O(n\log{k})$。

### code

```cpp
#include<bits/stdc++.h>
#define int long long
#define pb(a) push_back(a);
#define fi first
#define se second
using namespace std;
inline int rd(){
    int s=0,w=1;char ch=getchar();
    for(;ch<'0'||ch>'9';ch=getchar())if(ch=='-')w=-1;
    for(;ch>='0'&&ch<='9';ch=getchar())s=s*10+ch-'0';
    return s*w;
}
const int N=5e5+1,P=1e9+7;
typedef pair<int,int> PII;
int n,m,k,ans=1,flag;
int vis[N],rll[N];
vector<PII> a[N];
vector<int> youkino;
int tot;
int tr[N*20][2];
inline void add(int x,int y,int z){a[x].push_back({y,z});}
inline void dfs(int u){
    vis[u]=1;youkino.pb(rll[u]);
    for(PII ff:a[u]){
        int v=ff.fi,w=ff.se;
        if(vis[v]&&rll[v]!=(rll[u]^w))flag=0; 
        else if(!vis[v]){
            rll[v]=rll[u]^w;dfs(v);
        }
    }
}
inline int INS(int &x){if(!x)x=++tot;return x;}
inline void ins(int x,int p){
    for(int i=29;i>=0;--i){
        int bit=(x>>i)&1;
        p=INS(tr[p][bit]);
        // printf("%d %d\n",p,bit);
    }
}
inline int calc(int p,int b,int val){
    if(!tr[p][0]&&!tr[p][1]){
        if(val<=k)return 1;
        return 0;
    }
    int now=0;
    if(tr[p][0]&&tr[p][1]){
        now+=calc(tr[p][0],b-1,val+(1<<(b-1)));
        now+=calc(tr[p][1],b-1,val+(1<<(b-1)));
    }
    else{
        int bit=0;
        if(tr[p][0])bit=0;
        if(tr[p][1])bit=1;
        if(val+(1<<(b-1))<=k){
            now+=(1<<(b-1));//
            now+=calc(tr[p][bit],b-1,val+(1<<(b-1)));
        }
        else{
            now+=calc(tr[p][bit],b-1,val);
        }
    }
    // printf("test:%d %d %d %d\n",p,b,val,now);
    return now%P;
}
signed main(){
    n=rd();m=rd();k=rd();
    for(int i=1;i<=m;++i){
        int x=rd(),y=rd(),z=rd();
        add(x,y,z);add(y,x,z);
    }
    for(int i=1;i<=n;++i){
        if(vis[i])continue;
        youkino.clear();flag=1;
        dfs(i);//注意清空 trie .
        if(flag){
            // puts("ff");
            tot=1;for(int v:youkino)ins(v,1);
            ans=ans*calc(1,30,0)%P;
            // printf("%d\n",ans);
            for(int i=1;i<=tot;++i)tr[i][0]=tr[i][1]=0;
        }
        else{ans=0;break;}
    }
    cout<<ans;
    return 0;
}
```
