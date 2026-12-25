# 题解
首先，我们可以将三种点分开看。
* **1.** 对于放置一个 `x`，那么它所在的行与列最多只能存在一个 `x`或 `o`。（国际象棋放车问题，乐）
* **2.** 对于放置一个 `+`，那么他所在的两条对角线最多只能存在一个 `+` 或 `o`。（国际象棋放象问题，乐乐）

此时，我们发现两者之间是没有联系的，也就是可以单独进行放置处理。

这时候可能有细心的大神要问了：“那 `o` 呢？”

是的，`x` 和 `+` 与 `o` 都是有关系的，那么`o`此时看起来就很难处理了。

::::info[提示]
此时，根据同机房的大佬的提示，我们思考一个问题，对于一个 `o`，它的价值为什么是2，而不是3？

接着我们需要推出一个极其困难的等式，那就是 $$1+1=2$$ ！！！
::::

所以我们根据提示，发现 `x` 和 `+` 的总价值是等于 `o` 的价值的。

那么如果一个点既可以填 `x` 又可以填 `+`，这个点就可以填 `o`，而显然填 `o` 的价值也就是两者价值相加。

考虑一个贪心策略，我们此刻分别处理`x` 和 `+`。都是尽量的多放，因为两者互不干预那么获得的价值必定是最高的。

`x` 和 `+` 都是单独处理。`x`可以直接贪心的能放就放，直接枚举就行了。

`+` 有两个做法，第一种是对于整个平面旋转45度，然后用 `x` 的方法枚举。而我用的方法是直接建二分图跑最大匹配，对于每一个点如果他的主对角线和副对角线都是空的，就给当前点对 $(x,y)$ 连向节点 $(dx,dy)$，也就是对于主对角线和副对角线编号成节点连向它。

最后统计答案时对于同时被标记可以填 `x` 和 `+` 的点，就换填成 `o`。

::::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=105,M=205;
int n,m,p[M],vis[M],r[N],c[N],f[M],g[M],a[N][N],b[N][N];
char s[N][N];
vector<int> e[M];

struct node{
    char op;int x,y;
};

bool dfs(int u){
    for (int i=0;i<e[u].size();i++){
        int v=e[u][i];
        if (!vis[v]){
            vis[v]=1;
            if (!p[v]||dfs(p[v])){
                p[v]=u;
                return 1;
            }
        }
    }
    return 0;
}

signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    int T;cin>>T;
    for (int t=1;t<=T;t++){
        cin>>n>>m;
        for (int i=1;i<=n;i++){
            r[i]=c[i]=0;
            for (int j=1;j<=n;j++)  s[i][j]='.',a[i][j]=b[i][j]=0;
        }
        for (int i=1;i<=2*n-1;i++)  f[i]=g[i]=p[i]=0,e[i].clear();
        for (int i=1;i<=m;i++){
            char op;int x,y;
            cin>>op>>x>>y;
            s[x][y]=op;
            if (op=='+'||op=='o')   b[x][y]=1,f[x-y+n]=1,g[x+y-1]=1;
            if (op=='x'||op=='o')   a[x][y]=1,r[x]=1,c[y]=1;
        }
        //处理x
        for (int i=1,j=1;i<=n;i++){
            if (!r[i]){
                while(c[j]) j++;
                a[i][j]=1;j++;
            }
        }
        //建二分图
        for (int i=1;i<=n;i++){
            for (int j=1;j<=n;j++){
                int u=i-j+n,v=i+j-1;
                if (!f[u]&&!g[v])   e[u].push_back(v);
            }
        }
        //处理+
        for (int i=1;i<=2*n-1;i++){
            if (!f[i]){
                for (int j=1;j<=2*n-1;j++)  vis[j]=0;
                dfs(i);
            }
        }
        for (int v=1;v<=2*n-1;v++){
            if (p[v]){
                int u=p[v];
                int i=(u-n+v+1)/2,j=i-(u-n);
                b[i][j]=1;
            }
        }
        //答案统计
        int ans=0;
        vector<node> q;
        for (int i=1;i<=n;i++){
            for (int j=1;j<=n;j++){
                char op='.';
                if (a[i][j]&&b[i][j])       op='o',ans+=2;
                else if (a[i][j])           op='x',ans+=1;
                else if (b[i][j])           op='+',ans+=1;
                if (op!=s[i][j])    q.push_back((node){op,i,j});
            }
        }
        cout<<"Case #"<<t<<": "<<ans<<" "<<q.size()<<"\n";
        for (int i=0;i<q.size();i++){
            cout<<q[i].op<<" "<<q[i].x<<" "<<q[i].y<<"\n";
        }
    }
    return 0;
}
```
::::
