$30$ pts（$k=0$）：

这部分的分应该是比较容易得到的吧。

$k=0$，转换一下题目意思就是统计最短路个数，由于 $k=0$ 是没有 $0$ 边的，所以还不用判断是否有无穷中路线。

不过要注意的是一定要有 $vis$ 数组啊，不然会重复计算的，就错了。

$70$ pts（没有 $0$ 边）：

这一部分分是用 dp 来做的。

首先肯定还是要求最短路，定义 $dis_i$ 为 $1$ 到 $i$ 的最短路，$f_{i,j}$ 为比 $dis_i$ 多 $j$ 的方案数。

现在考虑怎么转移，假如现在 $k$ 可以到 $i$，边权为 $w$，并且是从 $f_{k,x}$ 转移到 $f_{i,j}$。

那么容易得到 $x+dis[k]+w-dis[i]=j$，移项得 $x=dis[i]-dis[k]+j-w$，那方程就是：$f[i][j]=\sum f[k][dis[i]-dis[k]+j-w]$（当然如果发现 $dis[i]-dis[k]+j-w\lt0$ 了直接跳过就好了）。

实际操作的时候用记忆化搜索实现就可以了。

$100$ pts：

现在考虑加上 $0$ 边该怎么办。

其实也比较简单，只用再记录一个 $vis_{i,j}$ 表示 $f_{i,j}$ 这个状态出现过没有。

如果存在环，从 $i$ 开始搜索的话（状态是 $f_{i,j}$），就会再次搜到 $i$（注意是搜索到 $i$，不是回溯到 $i$）。

那么假设这个环上的其他点为 $p_1,p_2,\dots,p_x$，边权为 $w_1,w_2,\dots,w_x$，假如回到 $i$ 的状态依旧是 $f_{i,j}$，就说明 $w_1+w_2+\dots +w_x=0$（$dis$ 会互相抵消掉），就是 $0$ 环，这时就输出 $-1$。

代码如下：
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=5e5+10;
const int INF=0x3f3f3f3f;
int read(){
    int x=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9'){
        if(ch=='-'){
            f=-1;
        }
        ch=getchar();
    }
    while(ch>='0'&&ch<='9'){
        x=x*10+ch-'0';
        ch=getchar();
    }
    return x*f;
}
void write(int x){
    if(x<0){
        putchar('-');
        x=-x;
    }
    if(x>9){
        write(x/10);
    }
    putchar(x%10+'0');
    return;
}
int T,n,m,k,p,t1,t2,flag,d[N],f[N][55],vis[N][55],first[N],v[N],w[N],nxt[N],First[N],V[N],W[N],Nxt[N];
priority_queue<pair<int,int>>q;
void add(int x,int y,int z){
    nxt[++t1]=first[x];
    first[x]=t1;
    v[t1]=y;
    w[t1]=z;
}
void Add(int x,int y,int z){
    Nxt[++t2]=First[x];
    First[x]=t2;
    V[t2]=y;
    W[t2]=z;
}
void dij(int s){
	int x,y,i;
	memset(d,127/3,sizeof d);
	q.push(make_pair(0,s));
    d[s]=0;
	while(!q.empty()){
		x=q.top().second;
        q.pop();
		for(i=first[x];i;i=nxt[i]){
			y=v[i];
			if(d[y]>d[x]+w[i]){
				d[y]=d[x]+w[i];
				q.push(make_pair(-d[y],y));
			}
		}
	}
}
int dfs(int now,int val){
	if(~f[now][val]){
        return f[now][val];
    }
	int i,to,num;
    f[now][val]=0;
    vis[now][val]=1;
	for(i=First[now];i;i=Nxt[i]){
		to=V[i];
		num=d[now]-d[to]+val-W[i];
		if(num<0){
            continue;
        }
		if(vis[to][num]){
            flag=1;
        }
		f[now][val]=(f[now][val]+dfs(to,num))%p;
	}
	vis[now][val]=0;
	return f[now][val];
}
signed main(){
	cin>>T;
	while(T--){
		int ans=0;
        t1=t2=flag=0;
        memset(f,-1,sizeof f);
        memset(first,0,sizeof first);
        memset(First,0,sizeof First);
		cin>>n>>m>>k>>p;
		for(int i=1,x,y,z;i<=m;i++){
			cin>>x>>y>>z;
			add(x,y,z);
            Add(y,x,z);
		}
		dij(1);
		for(int i=0;i<=k;i++){
            dfs(n,i);
        }
		if(flag){
            cout<<-1<<endl;
            continue;
        }
		memset(f,-1,sizeof f);
		f[1][0]=1;
		for(int i=0;i<=k;i++){
            ans=(ans+dfs(n,i))%p;
        }
		cout<<ans<<endl;
	}
	return 0;
}
```
