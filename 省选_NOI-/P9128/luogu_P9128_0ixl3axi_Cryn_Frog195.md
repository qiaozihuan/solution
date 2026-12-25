# 题意
你需要遍历整棵树，树上每个点有毒气，每个单位时间毒气量增长 $a_i$ 个单位，每个点毒气类型不同，每个点的毒气在你抵抗过后就不会对你产生伤害，有时你需要回来，有时不需要，问你最短的遍历时间和同时最少要抵抗的毒气总量。
# 当你有必要回来时
你会遍历 $2 \times (N - 1)$ 单位时间，显然进入子树后要走完，当你先遍历 $u$ 点对应的子树再遍历 $v$ 所在的子树，你在 $v$ 子树的时候每个点 $i$ 都要多抵抗 $sz_u \times a_i$ 的毒气，总共多 $2 \times sz_u \times \sum a_i$ 单位毒气，以此当 $sz_u \times \sum a_i < sz_v \times \sum a_j$ 时应先去 $a_u$。
# 当你没必要回来时
你可以呆在深度最大的点，但你要把其中一个含深度最大的点的子树放最后，而这会多 $\sum sz_v \times \sum a_i - \sum a_j \times sz_u$ 的毒气量。我们亦可以此贪心，但不要忘了你过去后继续走的情况。
# 注意事项

1. 请开 `long long`。
2. 不用回来时先把每颗子树放最后的额外贡献求出来，贪心时要算进去。
3. 你回去父节点要花时间。

# 代码

```cpp
#include<cstdio>
#include<algorithm>
#include<vector>
using namespace std;
int n,m,dep[200005];//sz[i]为第i颗子树的子树个数，ta[i]表示子树中a_i之和
vector<int>e[200005];
long long ta[200005],a[200005],sz[200005],ctr[200005];
bool ssp[200005];

void srh1(int nk){//用来求sz_i,ta_i,dep_i
	sz[nk] = 1,ta[nk] = a[nk];
	for(int i = 0; i < e[nk].size(); i ++){
		dep[e[nk][i]] = dep[nk] + 1; 
		srh1(e[nk][i]);
		 sz[nk] += sz[e[nk][i]];
		 ta[nk] += ta[e[nk][i]];
	} 
}

void srh2(int nk){//用来求ssp[i]
	for(int i = 0; i < e[nk].size(); i ++){
		srh2(e[nk][i]);
		ssp[nk] = ssp[nk] || ssp[e[nk][i]];
	} 
}

bool cmp(int x,int y){//遍历先后顺序 
	return ta[y] * sz[x] < ta[x] * sz[y];
} 
void ex_srh(int nk){
	if(e[nk].size() == 0)
		return;//不用调顺序 
	sort(e[nk].begin(),e[nk].end(),cmp);
	for(int i = 0; i < e[nk].size(); i ++){
		if(ssp[e[nk][i]])
			ex_srh(e[nk][i]);
	}
	int j = 0;
	unsigned long long atr = 0,atk = 0,pd = 9e18;
	for(int i = e[nk].size() - 1; i >= 0; i --){//留一个最后走 
		atk += ta[e[nk][i]];
		atr += sz[e[nk][i]];
	}
	for(int i = 0; i < e[nk].size(); i ++){//留一个最后走 
	    atk -= ta[e[nk][i]],atr -= sz[e[nk][i]];
		if(ssp[e[nk][i]] && atr * ta[e[nk][i]] - atk * sz[e[nk][i]] + ctr[e[nk][i]] < pd){
			j = i;
			pd = atr * ta[e[nk][i]] - atk * sz[e[nk][i]] + ctr[e[nk][i]];
		}
	}
	ctr[nk] = pd;
	//printf("%d %lld\n",nk,pd);
}
void srh3(int nk,bool flg){//用来求遍历顺序 
//printf("%d %s\n",nk,flg ? "Y" : "N");
	if(e[nk].size() == 0)
		return;//不用调顺序 
	sort(e[nk].begin(),e[nk].end(),cmp);
	if(flg){
		//printf("Y\n");
		int j = 0;
		unsigned long long atr = 0,atk = 0,pd = 9e18;
		for(int i = e[nk].size() - 1; i >= 0; i --){//留一个最后走 
			atk += ta[e[nk][i]];
			atr += sz[e[nk][i]];
		}
		for(int i = 0; i < e[nk].size(); i ++){//留一个最后走 
		    atk -= ta[e[nk][i]],atr -= sz[e[nk][i]];
			if(ssp[e[nk][i]] && atr * ta[e[nk][i]] - atk * sz[e[nk][i]] + ctr[e[nk][i]] < pd){
				j = i;
				pd = atr * ta[e[nk][i]] - atk * sz[e[nk][i]] + ctr[e[nk][i]];
			}
		}
		//printf("%d %d\n",j,e[nk].size());
		while(j < e[nk].size() - 1){//换到最后一个 
			swap(e[nk][j],e[nk][j + 1]);
			j ++;
		}
	}
	for(int i = 0; i < e[nk].size(); i ++){
		if(flg && i == e[nk].size() - 1)//北流了
			srh3(e[nk][i],true); 
		else
			srh3(e[nk][i],false);
	}
}

long long o;
long long ans;
void srh4(int nk){//求要对多少甘草 
//printf("%d\n",nk);
	ans += 1ll * a[nk] * o;
	//printf("%lld\n",1ll * a[nk] * o);
	for(int i = 0; i < e[nk].size(); i ++){
		o ++;
		srh4(e[nk][i]);
		o ++;//有来有回 
	}
}
int main(){
	scanf("%d%d",&n,&m);
	for(int i = 2; i <= n; i ++){
		int p;
		scanf("%d %d",&p,&a[i]);
		e[p].push_back(i);
	}
	if(m == 0){
		srh1(1);
		srh3(1,false);
		srh4(1);
		printf("%d %lld\n",((n - 1) << 1),ans);
	}
	else{
		srh1(1);
		int u = 0;
		for(int i = 1; i <= n; i ++){
			u = max(u,dep[i]);
		}
		for(int i = 1; i <= n; i ++){
			ssp[i] = (u == dep[i]);
		}
		srh2(1);
		//printf("FH\n");
		ex_srh(1);
		srh3(1,true);
		//printf("JJJ\n");
		srh4(1);
		printf("%d %lld\n",((n - 1) << 1) - u,ans);
	}
	return 0;
}
```
