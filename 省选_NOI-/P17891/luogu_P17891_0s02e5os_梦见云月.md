观察数据范围和题目要求不难想到换根 dp 和状压。

我们开个 $\texttt{up}$ 和 $\texttt{down}$ 分别维护在子树外和子树内的叶子到 $x$ 的状态是 $i$ 的数量。

$\texttt{up}+\texttt{down}$ 就是总数了。

$\texttt{down}$ 直接 dfs 来求，通过换根求 $\texttt{up}$，简单容斥一下，把自己原本子树内的减掉，父亲处的加上就好了。

然后对于每个 $i$ 作为根输出答案的时候注意考虑一下它是否度数为 $1$，做些处理就好。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long 
int n,m;
int a[1000005];
int down[200005][64];
int up[200005][64];
int W;
int cnt;
int in[1000005];
struct node{
	int nex,to;
}e[1000005];
int tot;
int he[1000005];

inline void add(int x,int y){
	e[++tot].nex=he[x];
	e[tot].to=y;
	he[x]=tot;
	return;
}



inline void dfs(int x,int fa){
	for (int i=he[x];i;i=e[i].nex){
		int v=e[i].to;
		if (v==fa){
			continue;
		}
		dfs(v,x);
		for (int s=0;s<(1<<m);s++){
            down[x][s|a[x]]+=down[v][s];
        }
	}
	return;
}
inline void DFS(int x,int fa){
	int f[65];
	int g[65];
	for (int i=0;i<64;i++){
		f[i]=0;
		g[i]=0;
	}
	for (int s=0;s<(1<<m);s++){
        f[s]=up[x][s]+down[x][s];
    }
    
	for (int i=he[x];i;i=e[i].nex){
		int v=e[i].to;
		if (v==fa){
			continue;
		}
		for (int s=0;s<(1<<m);s++){
        	g[s]=f[s];
        }
        for (int s=0;s<(1<<m);s++){
            if (down[v][s]){
                g[s|a[x]]-=down[v][s];
            }
        }

        for (int s=0;s<(1<<m);s++){
            up[v][s]=0;
        }

        for (int s=0;s<(1<<m);s++){
            if (g[s]){
                up[v][s|a[v]]+=g[s];
            }
        }
		DFS(v,x);
	}
	return;
}

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	for (int i=1;i<n;i++){
		int x,y;
		cin>>x>>y;
		add(x,y);
		add(y,x);
		in[x]++;
		in[y]++;
	}
	for (int i=1;i<=n;i++){
		int k;
		cin>>k;
		int s=0;
		for (int j=1;j<=k;j++){
			int x;
			cin>>x;
			s|=(1<<(x-1)); 
		}
		a[i]=s;
	}
	
	for (int i=1;i<=n;i++){
		if (in[i]==1){
			cnt++;
		}
		else{
			W|=a[i];
		}
	}
	
	
    for (int i=1;i<=n;i++){
        if (in[i]==1){
            down[i][a[i]]=1;
        }
    }
	dfs(1,0);
	DFS(1,0);
	

    for (int i=1;i<=n;i++){
        int w=cnt-(in[i]==1);
        int k=W|(in[i]==1?a[i]:0);
        int ans=1e18;

        for (int s=0;s<(1<<m);s++){
            if ((k&(~s))!=0){
            	continue;
			}

            int cnt=up[i][s]+down[i][s];
            if (in[i]==1 && a[i]==s){
            	cnt--;
			}
            ans=min(ans,w-cnt);
        }
        cout<<ans<<' ';
    }
    return 0;
}
```
