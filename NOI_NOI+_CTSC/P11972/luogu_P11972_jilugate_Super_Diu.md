模拟题。

# 思路

我们可以维护两条路径。

一条路径的行走方式为优先向右，其次向下；另一条为优先向下，其次向左。

如果这两条路径同时被一个家具挡住了，那么所有的路径都会被堵住，输出 $0$，不合法。

否则，输出 $1$，合法。

都放家具了，怎么更新路径呢？

分两种情况。

1. 两条路径都没有被家具挡住：不影响答案，标记有家具即可；

2. 有且仅有一条路径被挡住：从当前点一路回溯到这条路径上之前被挡住的点，从那个点开始更新路径。

预处理路径 $\mathcal{O(n\times m)}$，更新路径均摊 $\mathcal{O(n\times m)}$，最多更新 $q$ 次，总计 $\mathcal{O(n\times m+n\times m)}$，故可以通过本题。

:::success[code]
```cpp line-numbers
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e3+10;
int n,m;
int t;
bool a[N][N];
bool f1[N][N],f2[N][N];
struct note{
    int x,y;
};
vector<note> e;
bool dfs1(const int& x,const int& y){
    e.push_back({x,y});
    if(f1[x][y]||x==n&&y==m) return 1;
    if(y<m&&!a[x][y+1]&&dfs1(x,y+1)) return 1;
    if(y<m) a[x][y+1]=1;
    if(x<n&&!a[x+1][y]&&dfs1(x+1,y)) return 1;
    if(x<n) a[x+1][y]=1;
    e.pop_back();
    return 0;
}
bool dfs2(const int& x,const int& y){
    e.push_back({x,y});
    if(f2[x][y]||x==n&&y==m) return 1;
    if(x<n&&!a[x+1][y]&&dfs2(x+1,y)) return 1;
    if(x<n) a[x+1][y]=1;
    if(y<m&&!a[x][y+1]&&dfs2(x,y+1)) return 1;
    if(y<m) a[x][y+1]=1;
    e.pop_back();
    return 0;
}
void update1(const int& x,const int& y){
    f1[x][y]=0;
    int fx=x,fy=y;
    while(1){
        if(fx>1&&f1[fx-1][fy])
            fx--;
        else fy--;
        e.clear();
        f1[fx][fy]=0;
        if(dfs1(fx,fy)){
            int tx=e.back().x,ty=e.back().y;
            while(tx!=x||ty!=y){
                if(tx>1&&f1[tx-1][ty]||tx-1==x&&ty==y)
                    tx--;
                else ty--;
                f1[tx][ty]=0;
            }
            for(auto& t:e)
                f1[t.x][t.y]=1;
            break;
        }
        else
            a[fx][fy]=1;
    }
    return;
}
void update2(const int& x,const int& y){
    f2[x][y]=0;
    int fx=x,fy=y;
    while(1){
        if(fx>1&&f2[fx-1][fy])
            fx--;
        else fy--;
        e.clear();
        f2[fx][fy]=0;
        if(dfs2(fx,fy)){
            int tx=e.back().x,ty=e.back().y;
            while(tx!=x||ty!=y){
                if(tx>1&&f2[tx-1][ty]||tx-1==x&&ty==y)
                    tx--;
                else ty--;
                f2[tx][ty]=0;
            }
            for(auto& t:e)
                f2[t.x][t.y]=1;
            break;
        }
        else
            a[fx][fy]=1;
    }
    return;
}
signed main(){
    ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<=n;++i)
        for(int j=1;j<=m;++j)
            cin>>a[i][j];
    dfs1(1,1);
    for(auto& t:e)
        f1[t.x][t.y]=1;
    e.clear();
    dfs2(1,1);
    for(auto& t:e)
        f2[t.x][t.y]=1;
    e.clear();
    cin>>t;
    while(t--){
        int x,y;
        cin>>x>>y;
        if(f1[x][y]&&f2[x][y]){
            cout<<"0\n";
            continue;
        }
        cout<<"1\n";
        a[x][y]=1;
        if(f1[x][y])
            update1(x,y);
        if(f2[x][y])
            update2(x,y);
    }
    return 0;
}
```
:::

感谢 @[yuhong056](luogu://user/1070026) 指出的表述问题。
