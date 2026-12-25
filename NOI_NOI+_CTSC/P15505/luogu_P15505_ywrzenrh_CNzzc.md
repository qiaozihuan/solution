# P15505 [CEOI 2012] 帆船比赛

由于每选一条边都会将图分为两半，而且两部分不会走到，故考虑划分为子问题。

考虑进行区间 dp：

$dp_{a,b,p}$：在弧 $[a,b]_p$ 内，以 $a$ 为起点、终点任意（不要求是 $b$）的最长不交叉路径的边数。

$f_{a,b,p}$：在弧 $[a,b]_p$ 内，以 $a$ 为起点、终点必须恰好是 $b$ 的最长不交叉路径的边数。

**注意：** $dp$ 不要求终点在 $b$，$f$ 则强制性要求终点在 $b$。

## 转移

枚举当前边 $(a,b)$ 和下一个点 $c$，分类讨论走到 $c$ 之后再往哪里走。

由于 $k=1$ 肯定不劣于 $k=0$，考虑先对 $k=0$ 计算答案：

枚举第一条边 $(a,b)$，则答案为 $\max(dp_{b,a,0},\,dp_{b,a,1})+1$。

考虑对 $k=1$ 计数：

### 暴力做法

枚举四个点分别构成第一条边和跨越第一条边的两点。

设路径为 $x\to y\to\cdots\to z\to w\to\cdots$，方向为 $p$。

则答案为：

$$
ans = 1 + f_{y,z,p} + 1 + \max(dp_{w,y,p},\,dp_{w,x,p\oplus 1}).
$$

时间复杂度 $O(n^4)$。

观察最后一项，$w$ 只与 $x$ 和 $y$ 其中一个有关。

考虑固定 $(y,z,w)$ 和 $(x,y,z)$ 进行计数。

时间复杂度 $O(n^3)$。

## 参考实现

```cpp
#include<bits/stdc++.h>
#define ll long long
#define endl '\n'
#define pr(x) pair<x,x>
#define up(i,j,k,l) for(int i=j;i<=k;i+=l)
#define down(i,j,k,l) for(int i=j;i>=k;i-=l)
using namespace std;
const int N=5e2+10,NEG=-1e8;
int n,k;
int g[N][N];
// dp[a][b][0] 表示起点为 a，在 a~b 顺时针范围内的最长路，不要求终点
int dp[N][N][2];
// f[a][b][0] 表示起点为 a，在 a~b 顺时针范围内以 b 为终点的最长路
int f[N][N][2];
void ckmx(int &x,int y)
{
    if(x<y){
        x=y;
    }
    return;
}
int nxt[N][2];
void initnxt()
{
    up(i,1,n,1){
        nxt[i][0]=(i-2+n)%n+1;
        nxt[i][1]=i%n+1;
    }
    return;
}
void calcdpansf()
{
    up(i,1,n,1){
        up(j,1,n,1){
            dp[i][j][0]=dp[i][j][1]=0;
            f[i][j][0]=f[i][j][1]=NEG;
        }
    }
    up(i,1,n,1){
        f[i][i][0]=f[i][i][1]=0;
    }
    int delta,b;
    up(len,0,n-1,1){
        up(p,0,1,1){
            if(p==0){
                delta=(-1+n)%n;
            }
            else{
                delta=1;
            }
            up(a,1,n,1){
                b=(a-1+delta*len)%n+1;
                if(len){
                    for(int c=nxt[a][p];;c=nxt[c][p]){
                        if(g[a][c]){
                            ckmx(f[a][b][p],1+f[c][b][p]);
                        }
                        if(c==b){
                            break;
                        }
                    }
                    for(int c=nxt[a][p];c!=b;c=nxt[c][p]){
                        if(g[a][c]){
                            ckmx(dp[a][b][p],1+max({dp[c][b][p],dp[c][a][p^1],0}));
                        }
                    }
                }
            }
        }
    }
    return;
}
int mx[N];
int bt,ans,pt;
void solve()
{
    cin>>n>>k;
    int u;
    up(i,1,n,1){
        while(cin>>u && u){
            g[i][u]=1;
        }
    }
    initnxt();
    calcdpansf();
    up(a,1,n,1){
        bt=0;
        up(b,1,n,1){
            if(g[a][b]){
                bt=max(bt,max(dp[b][a][0],dp[b][a][1])+1);
            }
        }
        if(bt>ans){
            ans=bt;
            pt=a;
        }
    }
    if(k){
        int s;
        up(p,0,1,1){
            up(y,1,n,1){
                for(int z=nxt[y][p];z!=y;z=nxt[z][p]){
                    s=0;
                    bt=0;
                    for(int x=nxt[z][p];x!=y;x=nxt[x][p]){
                        if(g[x][y]){
                            s=x;
                            break;
                        }
                    }
                    if(s==0){
                        continue;
                    }
                    for(auto w=nxt[s][p];w!=y;w=nxt[w][p]){
                        if(g[z][w]){
                            ckmx(bt,1+f[y][z][p]+1+dp[w][y][p]);
                        }
                    }
                    if(bt>ans){
                        ans=bt;
                        pt=s;
                    }
                    else if(bt==ans){
                        pt=min(pt,s);
                    }
                }
            }
            up(x,1,n,1){
                up(z,1,n,1){
                    mx[z]=NEG;
                }
                bt=0;
                for(int y=nxt[x][p^1];y!=x;y=nxt[y][p^1]){
                    for(int z=nxt[y][p];z!=x;z=nxt[z][p]){
                        if(g[z][y] && mx[z]>NEG/2){
                            ckmx(bt,mx[z]+1+dp[y][x][p^1]);
                        }
                    }
                    if(g[x][y]){
                        for(int z=nxt[y][p];z!=x;z=nxt[z][p]){
                            if(f[y][z][p]>NEG/2){
                                ckmx(mx[z],1+f[y][z][p]);
                            }
                        }
                    }
                }
                if(bt>ans){
                    ans=bt;
                    pt=x;
                }
                else if(bt==ans){
                    pt=min(pt,x);
                }
            }
        }
    }
    cout<<ans<<endl;
    cout<<pt<<endl;
	return;
}
int main()
{
	//ios::sync_with_stdio(false);
	//cin.tie(0);
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	int _=1;
	//cin>>_;
	up(i,1,_,1){
		solve();
	}
	return 0;
}
```
