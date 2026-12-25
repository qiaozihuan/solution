## 题解：P4890 Never·island
### 思路

正难则反，考虑最长关门时间。

考虑时间轴上的相邻关键点之间的时间段贡献，这里要分类讨论：

对于时间轴上相邻的两个点

1. 若前者为离开，后者也为离开，则分配一把钥匙给前者即可得到此段贡献，即让前者关门。
2. 若前者为进入，后者也为进入，则分配一把钥匙给后者可得到此段贡献。
3. 若前者为进入，后者为离开，则无需分配给他们都可以获得此段贡献。
4. 若前者为离开，后者为进入，则他们要同时被分配到钥匙才可以得到贡献；特别的，若前者、后者是同一个人则只要分配给其即可。

前面的好处理，发现第四种比较棘手，要被同时分配的人的关系似乎很乱啊，且好像又不连续。

但是由于限制条件，我们观察到一个人 $x$ 至多只会有一个人 $y$ 在前面要与他一起被分配，这个人 $x$ 还至多只会有一个人 $z$ 在后面要与他一起被分配。所以，只要恰当安排顺序，把他们都安排在一起去考虑 $dp$，每个人都可以从前一个人去更新。

我们设 $dp_{i,j,0/1}$ 表示考虑到第 $i$ 个人，一共分配了 $j$ 把钥匙，第 $i$ 个人要不要被分配的最长关门时间，最终状态是 $dp_{n,k,0}$ 和 $dp_{n,k,1}$。初始化 $dp_{0,0,0}$ 为第三种情况一定能选的贡献。

### Code
```cpp
#include<bits/stdc++.h>
#define pb push_back

const int N=2010;
using namespace std;
using ll=long long;

int n,m,k,cnt,f[N][N][2],val[N],u[N],alws,p[N],tot;
vector<int>e[N];
struct TimeStamp{
	int t,id;bool flag;
	bool operator <(const TimeStamp x)const{
		return t<x.t;
	}
}q[N<<1];
void restructure(){
	for(int i=1;i<=n;i++){
		if(!u[i]){
			p[++tot]=i;
			int it=i;
			while(!e[it].empty()){
				it=e[it][0];
				p[++tot]=it;
			}
		}
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>k;
	for(int i=1;i<=n;i++){
		int l,r;cin>>l>>r;
		q[++cnt]=(TimeStamp){l,i,0},q[++cnt]=(TimeStamp){r,i,1};
	}
	sort(q+1,q+cnt+1);
	for(int i=2;i<=cnt;i++){
		int time=q[i].t-q[i-1].t;
		if(!q[i-1].flag&&!q[i].flag)val[q[i-1].id]+=time;
		else if(q[i-1].flag&&q[i].flag)val[q[i].id]+=time;
		else if(q[i-1].flag&&!q[i].flag)alws+=time;
		else
			if(!(q[i-1].id^q[i].id))val[q[i].id]+=time;
			else  e[q[i-1].id].pb(q[i].id),u[q[i].id]+=time;
	}
	restructure();//重构顺序
	f[0][0][0]=alws;
	for(int i=1;i<=n;i++){
		for(int j=0;j<=k;j++){
			for(auto last:{0,1}){
				if(!f[i-1][j][last])continue;
				f[i][j][0]=max(f[i][j][0],f[i-1][j][last]);
				f[i][j+1][1]=max(f[i][j+1][1],f[i-1][j][last]+last*u[p[i]]+val[p[i]]);
			}
		}
	}
	cout<<q[cnt].t-q[1].t-max(f[n][k][0],f[n][k][1])<<'\n';
	return 0;
}
```
