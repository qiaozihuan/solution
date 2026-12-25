给一个比较新的 dp。

如果两个区间首尾连在一块了，为了避免算重，我们钦定不存在这种区间，而是视作一个大区间。记 $f_{i,j,k}$ 表示考虑到第 $i$ 位，已经有 $j$ 个区间开头了（操作了 $j$ 次），其中有 $k$ 个区间还没结尾。转移的话，我们考虑这 $k$ 个区间有几个要继续接续，以及要新开多少个区间。根据上面性质，如果这 $k$ 个区间不全部接续，是不能开新区间的。

~~懒得打了~~直接给出这部分转移的代码：

```cpp
f[l - 1][0][0] = 1;
        for(int i = l - 1;i < r;i ++){
            for(int j = 0;j <= t;j ++){
                for(int k = 0;k <= j;k ++){
                    for(int p = 0;p < k;p ++) f[i + 1][j][p] = (f[i + 1][j][p] + f[i][j][k] * (a[i + 1] + p) % mod);
                    for(int p = 0;p <= t - j;p ++) f[i + 1][j + p][k + p] = (f[i + 1][j + p][k + p] +  f[i][j][k] * (a[i + 1] + k + p) % mod);
                }
            }
        }
```

然后就是套路的把状态压成一维，上个线段树维护矩阵优化 dp。

```cpp
#include <bits/stdc++.h>
#define pii pair<int,int>
#define fi first
#define se second
using namespace std;

const int N = 1e5 + 10,mod = 10007;

struct node{
    int mat[10][10];
    node(){memset(mat,0,sizeof(mat));}
    node operator * (const node &tmp){
        node ans;
        for(int i = 0;i <= 9;i ++){
            for(int j = 0;j <= 9;j ++){
                for(int k = 0;k <= 9;k ++){
                    ans.mat[i][j] += (mat[i][k] * tmp.mat[k][j] % mod);
                }
            }
        }
        for(int i = 0;i <= 9;i ++){
            for(int j = 0;j <= 9;j ++) ans.mat[i][j] %= mod;
        }
        return ans;
    }

    int* operator [] (const int &x){return mat[x];}
}b[N],t[N * 4];

int a[N],f[10];

int mp(int x,int y){return x * (x + 1) / 2 + y;}
void add(int &x,int y) {x = (x + y) % mod;}

void mul(node x){
    int g[10] = {0};
    for(int i = 0;i < 10;i ++){
        for(int j = 0;j < 10;j ++){
            add(g[i],f[j] * x[i][j] % mod);
        }
    }
    memcpy(f,g,sizeof(f));
}

void pushup(int u){
    t[u] = t[u << 1 | 1] * t[u << 1];
}

void build(int u,int l,int r){
    if(l == r){
        t[u] = b[l];return;
    }
    int mid = (l + r) >> 1;
    build(u << 1 | 1,mid + 1,r);
    build(u << 1,l,mid);
    pushup(u);
}

void query(int u,int l,int r,int ql,int qr){
    if(ql <= l && r <= qr){mul(t[u]);return;}
    int mid = (l + r) >> 1;
    if(ql <= mid) query(u << 1,l,mid,ql,qr);
    if(qr > mid) query(u << 1 | 1,mid + 1,r,ql,qr);   
}

signed main(){
    ios::sync_with_stdio(0); 
    cin.tie(0);

    int n,q,t;cin >> n >> q >> t;
    for(int i = 1;i <= n;i ++){
        cin >> a[i];
        for(int j = 0;j <= t;j ++){
            for(int k = 0;k <= j;k ++){
                for(int p = 0;p < k;p ++) add(b[i][mp(j,p)][mp(j,k)],a[i] + p);
                for(int p = 0;p <= t - j;p ++) add(b[i][mp(j + p,k + p)][mp(j,k)],a[i] + k + p);
            }
        }
    }
    build(1,1,n);
    while(q --){
        int l,r;
        cin >> l >> r;
        memset(f,0,sizeof(f));f[0] = 1;
        query(1,1,n,l,r);
        int sum = 0;
        for(int i = 0;i < 10;i ++){
            sum = (sum + f[i]) % mod;
        }
        cout << sum << '\n';
    }
    
    return 0;
}
```
