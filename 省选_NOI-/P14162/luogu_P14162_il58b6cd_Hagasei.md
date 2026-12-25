vp。场上我根本没开这题，下来队友说这题做法有意思，我秒了一个比题解更有意思的做法。

这个限制其实几何意义很强。考虑平面点集 $(i,a_i)$，两个点有边 iff 在同一条斜率 $+1$ 或 $-1$ 的直线上。不妨旋转 $45\degree$，则两点有边 iff 有一维坐标相同。

虽然行列是对称的，但是不妨打破对称性思考。则有解 iff 能选出若干同行的对，使每列都剩下偶数个点。

**这是模板线性基。**

每一行的线性基构造如下：

```plain
o oo oo
1     1
  1   1
   1  1
     11
```

易知其能且仅能异或出所有选偶数个数的方案。

但是向已有的线性基里插入是不平凡的，暴力做大的线性基复杂度堪忧，但是我们的线性基不但稀疏，而且每行只有两个位置有值。

考虑线性基一次匹配的过程，是遇到最高位相同则异或一次，在此线性基中其实是把高位替换到原本该位置对应的低位，于是我们有了简单的 $O(n)$ 插入的方法。

那么它能优化吗？其实也很简单。只需要把线性基里已经有的那些数高位向低位连边，那么刚才的替换其实就是在树上跳父亲。

但是我们并不想两边轮流成为最高位。于是我们将每个集合按照最右点的编号排序，这样在该数加入以前，线性基里没有比该数低位更低的数。于是高位可以一次跳到根，直接用并查集维护即可。

于是我们就做完判断正误了。

我以为这就做完了。。。我觉得这题码量极小思路清奇太好了，然后码完一看怎么要输出方案哥们你怎么不早告诉我。

一般线性基求方案的做法显然不适用。我乱搞了好多种贪心无果，一度想要放弃，毕竟线性基和求方案确实不搭。某天吃饭的时候口胡了一下居然胡出来了。

我们的线性基最后会求出来，要用哪些列的 pair 异或出答案行的奇偶性。先考虑一个 pair，问题实际是如何求出用若干（$i$ 的列，$i$ 所属集合最右点的列）表示出此 pair，那么给这些点对在图上连边，任何一条 pair 之间的路径依次选择之后都能异或出此 pair。注意此时应该用这条边原本对应的下标而不是列下标。

考虑有多个 pair 怎么做。我们拿出此图的任意生成树，每个 pair 都能用树上差分打标记。因为此标记是异或所以我们连 LCA 都不需要。

那么我们选择了若干对点用于异或出那些 pair，但是其实这些点对依然会有重复的。但是因为我们的选择都选的同行的两个点，而同行里点对具体是谁和谁是没关系的。于是我们把“需要选择奇数次”的点都拿出来。因为每一次都在一行选两个数，所以一行里这样的点也有偶数个。我们直接从左往右把这些点如 `o-o o-o` 这样连起来，行的方案就构造完毕了。然后还需要把每一列剩下的点也如上匹配上。

最后复杂度 $O(n\log n)$，瓶颈是排序。

代码其实也不难写。这个思想太有意思了。故记录之。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=1e5+5;
int f[MAXN],b1[MAXN],rk[MAXN],str[MAXN],bin2[MAXN],R[MAXN],tag[MAXN];
int ans[MAXN],vis[MAXN],fa[MAXN],val[MAXN];
vector<int> v[MAXN];
vector<pair<int,int> > G[MAXN];
struct node{int a,i;} a[MAXN];
inline int anc(int x){return x==f[x]?x:f[x]=anc(f[x]);}
void dfs(int x){
    vis[x]=1;
    for(auto&[y,w]:G[x]) if(!vis[y]) fa[y]=x,dfs(y);
}
void dfs2(int x){
    vis[x]=0;
    for(auto&[y,w]:G[x]) if(vis[y]){
        dfs2(y);
        if(val[y]) ans[w]^=1,ans[R[w]]^=1;
        val[x]^=val[y];
    }
}
int main(){
#ifndef ONLINE_JUDGE
    freopen("in","r",stdin);
    freopen("out","w",stdout);
#endif
    int T,n=0;
    scanf("%d",&T);
    while(T--){
        for(int i=1;i<=n;i++) v[i].clear(),G[i].clear();
        scanf("%d",&n);
        for(int i=1;i<=n;++i){
            scanf("%d",&a[i].a);
            f[i]=rk[i]=a[i].i=i;
            tag[i]=ans[i]=vis[i]=str[i]=bin2[i]=val[i]=0;
        }
        sort(a+1,a+n+1,[](node p,node q){return p.a+p.i<q.a+q.i;});
        int l1=0;
        for(int i=1;i<=n;++i){
            if(i==1||a[i].a+a[i].i!=a[i-1].a+a[i-1].i) ++l1;
            b1[a[i].i]=l1;
            str[l1]^=1,bin2[l1]^=1;
        }
        sort(a+1,a+n+1,[](node p,node q){return p.a-p.i<q.a-q.i;});
        int l=0;
        for(int i=1;i<=n;++i){
            if(i==1||a[i].a-a[i].i!=a[i-1].a-a[i-1].i){
                sort(v[l].begin(),v[l].end(),[](int p,int q){return b1[p]<b1[q];});
                ++l;
            }
            v[l].push_back(a[i].i);
        }
        sort(v[l].begin(),v[l].end(),[](int p,int q){return b1[p]<b1[q];});
        sort(rk+1,rk+l+1,[](int p,int q){return b1[v[p].back()]<b1[v[q].back()];});
        for(int _=1,i;i=rk[_],_<=l;++_) for(int&j:v[i]){
            // assert(anc(b1[j])<=b1[v[i].back()]);
            f[anc(b1[j])]=b1[v[i].back()];
            R[j]=v[i].back();
            G[b1[j]].push_back({b1[R[j]],j});
            G[b1[R[j]]].push_back({b1[j],j});
        }
        bool flag=1;
        for(int i=1;i<=l1;++i) if(str[i]){
            flag&=f[i]!=i;
            str[anc(i)]^=1;
            val[i]^=1;
            val[anc(i)]^=1;
        }
        if(!flag){puts("No"); continue;}
        puts("Yes");
        for(int i=1;i<=l1;++i) if(!vis[i]) fa[i]=0,dfs(i);
        for(int i=1;i<=l1;++i) if(vis[i]) dfs2(i);
        for(int _=1,i;i=rk[_],_<=l;++_) {
            int las=0;
            for(int&j:v[i]) if(ans[j]){
                if(las) cout<<las<<" "<<j<<'\n',las=0;
                else las=j;
            }
        }
        int las=0;
        sort(a+1,a+n+1,[](node p,node q){return p.a+p.i<q.a+q.i;});
        for(int j=1,i;i=a[j].i,j<=n;++j) if(!ans[i]){
            if(las) cout<<las<<" "<<i<<'\n',las=0;
            else las=i;
        }
    }
}
```
