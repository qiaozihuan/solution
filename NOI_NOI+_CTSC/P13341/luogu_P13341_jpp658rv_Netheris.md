模拟赛题，赛时场切了，写个题解。

$12$ 种类型这个限制很特别，因为可以发现我们能通过将若干个绑定在一起，使得 $12$ 种变成 $1,2,3,4,6$ 中的一个。

然后考虑什么情况下不会有平局，一个显然的局面是：假设当前有 $y$ 个怪兽，要选出 $x$ 个类型，那么只要有 $\binom{y}{x}$ 个人即可。

然后差不多就做完了？跑一个 `dp`，设 $f_i$ 表示选 $i$ 个人最少要几个怪兽，转移是平凡的。

```cpp
#include<bits/stdc++.h>
using namespace std;
inline int read(){
	int x=0;bool f=0;char ch=getchar();
	while(ch<'0'||ch>'9')f^=(ch=='-'),ch=getchar();
	while('0'<=ch&&ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	return f?-x:x;
}
int C[55][55];
inline void init(const int n=50){
	for(int i=0;i<=n;i++)C[i][0]=1;
	for(int i=1;i<=n;i++)for(int j=1;j<=i;j++)C[i][j]=min(55,C[i-1][j]+C[i-1][j-1]);
}
int vis[55];
vector<vector<int> >ans;

vector<int>a[114];

int b[114];

void dfs(int x,int n,int m,int las){//choose m in n
	if(x==m+1){
		vector<int>tp;
		for(int i=1;i<=m;i++){
			for(int x:a[b[i]])tp.push_back(x);
		}
		ans.push_back(tp);
		return;
	}
	for(int i=las+1;i<=n;i++)b[x]=i,dfs(x+1,n,m,i);
}

inline void work(int x,int y){
	int p=0;
	
	int now=0;
	for(int i=0;i<50;i++)now+=(vis[i]==0);
//	printf("[%d,%d]\n",now,y*(12/x));
	
	for(int i=1;i<=y;i++){
		a[i].clear();
		for(int o=1;o<=12/x;o++){
			while(vis[p])p++;
			a[i].push_back(p);
			vis[p]=1;
		}
	}
	dfs(1,y,x,0);
}

int f[55];
struct node{
	int x,y;
};
vector<node>g[55];

int main(){init();
	freopen("little.in","r",stdin);
	freopen("little.out","w",stdout);
	int n=read();
	if(n==1){puts("0 1 2 3 4 5 6 7 8 9 10 11");exit(0);}
	
	for(int i=1;i<=50;i++)f[i]=55;
	
	for(int i=1;i<=n;i++){
		for(int x=1;x<=12;x++)if(12%x==0)for(int y=x;y<=50;y++){
			if(C[y][x]>i)continue;
			if(f[i-C[y][x]]+y*(12/x)<f[i]){
				f[i]=f[i-C[y][x]]+y*(12/x);
				g[i].clear();
				g[i]=g[i-C[y][x]];
				g[i].push_back({x,y});
			}
		}
	}
	
	
	
//	for(int i=4;i;i--)if(12%i==0){
//		int tp=calc(n,i);
//		while(tp)n-=tp,tp=calc(n,i);
//	}
	
	
//	for(int i=1;i<=n;i++){
//		printf("f[%d]=%d\n",i,f[i]);
//	}
	
	for(node it:g[n])work(it.x,it.y);
	
	for(vector<int>it:ans){
		for(int x:it)printf("%d ",x);
		puts("");
	}
	
	return 0;
}

```
