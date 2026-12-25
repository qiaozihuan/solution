## 闲话

困难题，怎么有人写题解了。

## 思路

先弱化问题，考虑区间为 $[1,n]$ 怎么做。显然可以贪心：每次找到假设加满油能到达的点中，价格比当前点小的第一个。若不存在，则加满，然后走到价格最小的。单调栈求出下一个比当前点小的点，双指针求出加满油可以到达的区间，ST 表 $O(1)$ 查询区间最小值，预处理出这一堆东西即可做到 $O(nq)$。

考虑加速这个过程。显然每个点可以走到的点是一个定点，可以预处理得出。连边可以得到一颗树。每次即跳到祖先处。强化条件，若油箱里没有剩余的油，则直接加即可，但是很可能会剩一些油。

肯定无法枚举这个值预处理，考虑转化为没油的情况，即在钦定没油的基础上减去多余的贡献。具体地，由于上面的策略，易得减去的一定是当前油多走的距离乘以当前油的价格。

由于没有修改，考虑支持合并的静态工具，可以选择倍增。复杂度 $O(n\log n)$。

更具体地，维护 $fa_{i,j}$ 表示点 $i$ 向上跳 $2^j$ 步到达的节点，$rem_{i,j}$ 表示此时剩下的油能走到多远，$cost_i$ 表示所需代价。查询的时候，即没有初始油的答案减去初始油造成的贡献，后者即走初始油长度所需的最小代价。

## AC CODE
```c++
#include <iostream>
#include <stack>
using namespace std;

const int N=1000005,LOGN=21;

int lg[N]; 

int p[N],l[N];
long long faddl[N];

int st[N][LOGN],stid[N][LOGN];
int nxt[N],nxtv[N];
int fa[N][LOGN];
long long cost[N][LOGN],rem[N][LOGN];

void initst(int n){
	for(int i=1;i<=n;++i){
		stid[i][0]=i;
	}for(int j=1;j<LOGN;++j){
		for(int i=1;i+(1<<j)-1<=n;++i){
			if(p[stid[i][j-1]]<p[stid[i+(1<<(j-1))][j-1]]){
				stid[i][j]=stid[i][j-1];
			}else{
				stid[i][j]=stid[i+(1<<(j-1))][j-1];
			}
		}
	}
}
int getminid(int l,int r){
	int clg=lg[r-l+1];
	if(p[stid[l][clg]]<p[stid[r-(1<<clg)+1][clg]]){
		return stid[l][clg];
	}else return stid[r-(1<<clg)+1][clg];
}

long long query(int s,long long tlen){
	long long ans=0,v=faddl[s];
	for(int j=LOGN-1;j>=0;--j){
		if(fa[s][j] && rem[s][j]<tlen){
			ans+=cost[s][j]-(v-faddl[s])*p[s];
			v=rem[s][j];
			s=fa[s][j];
//			cout<<"-=-=> "<<j<<' '<<s<<' '<<v<<' '<<clst<<' '<<ans<<'\n';
		}
	}ans+=p[s]*(tlen-v);
	return ans;
}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	lg[1]=0;
	for(int i=2;i<N;++i){
		lg[i]=lg[i-1]+(i==(1<<(lg[i-1]+1)));
	}
	
	int n,m;
	long long v;
	cin>>n>>m>>v;
	for(int i=1;i<=n;++i){
		cin>>p[i];
	}for(int i=2;i<=n;++i){
		cin>>l[i];
		faddl[i]=faddl[i-1]+l[i];
	}
	
	initst(n);
	stack<int> stk;
	stk.push(n+1);
	for(int i=n;i>=1;--i){
		while(p[stk.top()]>p[i]){
			stk.pop();
		}nxt[i]=stk.top();
		stk.push(i);
	}nxtv[0]=1;
	for(int i=1;i<=n;++i){
		nxtv[i]=nxtv[i-1];
		while(nxtv[i]<=n && faddl[nxtv[i]]-faddl[i]<=v){
			++nxtv[i];
		}--nxtv[i];
	}
	for(int i=1;i<=n;++i){
		if(nxt[i]<=nxtv[i]){
			fa[i][0]=nxt[i];
			rem[i][0]=faddl[fa[i][0]];
			cost[i][0]=(faddl[fa[i][0]]-faddl[i])*p[i];
		}else{
			fa[i][0]=getminid(i+1,nxtv[i]);
			rem[i][0]=faddl[i]+v;
			cost[i][0]=v*p[i];
		}
//		cout<<fa[i][0]<<' ';
//		cout<<"---> "<<i<<' '<<0<<' '<<fa[i][0]<<' '
//			<<rem[i][0]<<" "<<cost[i][0]<<' '<<lst[i][0]<<'\n';
	}//cout<<'\n';
	for(int j=1;j<LOGN;++j){
		for(int i=1;i<=n;++i){
			int rfa=fa[i][j-1];
			fa[i][j]=fa[fa[i][j-1]][j-1];
			cost[i][j]=cost[i][j-1]+cost[rfa][j-1]-(rem[i][j-1]-faddl[rfa])*p[rfa];
			rem[i][j]=rem[rfa][j-1];
		}
	}
	
	while(m--){
		int s,t;
		long long v;
		cin>>s>>t>>v;
		if(v>=faddl[t]-faddl[s]){
			cout<<"0\n";
			continue;
		}
		
		cout<<query(s,faddl[t])-query(s,faddl[s]+v)<<'\n';
	}
	return 0;
}
```
