这是一个悲伤的故事。

这个人在考场上花了一个半小时想会了 D2T1，然后担心自己写不出来，然后先去开了 T2，然后成功看错题。浪费 1.5h 后抓紧写T1，写了个正解，然后来不及调，结果暴力还挂了，送走自己。

考后花半小时调了出来，气死自己。

我们贪心地考虑这个问题。

我们第一次必定会访问到可以访问到的最大的 $j$。考虑如何求出取每个 $Q$ 的代价。

设 $dp_{i,j}$ 表示最少花费多少，使得在以 $i$ 为根的子树中，$Bob$ 第一次取到的是 $j$。

转移是好转移的。

假如 $j$ 是 $i$ 左子树中的点，且右子树中有比它小的，那么 $dp_{i,j}=\min(\min_{k>i}dp_{rs,k},w_i)+dp_{ls,j}$。

假如 $j$ 是 $i$ 右子树的点，且左子树中有比它小的，那么 $dp_{i,j}=\min_{k>j} dp_{ls,k} + dp_{rs,j}$。

可以使用双指针使得单次转移复杂度为线性，因为是满二叉树，所以 dp 复杂度为 $O(n2^n)$。

考虑求出 dp 数组后，怎么求答案。

我们先找到最大的，且代价小于 $K$ 的 $j$。那么第一次我们一定会走到 $j$。那么从 $j$ 回溯到根的时候，我们必定会访问与路径相邻的子树，那么我们再去走这些子树，发现就是原问题的一个子问题，可以递归求解。

那么我们只需要再讨论一下我们从路径上走到相邻子树的情况。假设现在我们在当前子树中选了一个最优的 $j$。

第一种情况：我们在路径的 $u$ 节点上，且是父亲 $v$ 的右儿子，现在我们要递归左儿子。若现在 $j$ 小于左儿子的最小值，那么直接递归即可。否则，左儿子的一个 $dp_{ls,k} (k>j)$ 已经被了减掉了，那么就需要把左儿子中的每个 $j$ 的代价都减去 $dp_{ls,k}$，然后再递归。

第二种情况：我们在路径的 $u$ 节点上，且是父亲 $v$ 的左儿子，现在我们要递归右儿子。若现在 $j$ 小于右儿子的最小值，那么直接递归即可。若没有在父亲上放石像更优，则右儿子的一个 $ dp_{rs,k}(k>j)$ 已经被了减掉了，那么就需要把右儿子中的每个 $j$ 的代价都减去 $dp_{rs,k}$，然后再递归。若放了石像更优，那么我们就把右儿子的 $dp_{rs,k}(k>j)$ 都减去 $w_v$。因为假设选了这些 $k$，父亲结点上的就不必放石像了。然后递归求解。

这部分分治的复杂度也是 $O(n2^n)$ 的，所以总复杂度为 $O(n2^n)$。

还需要在 dp 是记录一下每个状态是那个最优情况转移过来的，方便分治。

代码：

```
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=(1<<17)+10,inf=1e18;
struct tree{
	int ls,rs,val,fa;
}t[N];
int jl[N];
int T,n,k;
vector<int>ans;
int mi[N];
struct node{
	int id,val;
};
struct trp{
	int id,v1,v2;
};
bool operator < (node a,node b){return a.id<b.id;}
vector<node>dp[N];
vector<trp>cp[N];   //记录 dp 数组是如何转移过来的。
int mxl[N],mxr[N];
int ct[N];
void prep(int u){
	if(!t[u].ls){
		mi[u]=t[u].val;
		return;
	}
	prep(t[u].ls);prep(t[u].rs);
	mi[u]=min(mi[t[u].ls],mi[t[u].rs]);
}
void dfs(int u){
	if(!t[u].ls){
		dp[u].push_back((node){t[u].val,0});
		return;
	}
	dfs(t[u].ls);dfs(t[u].rs);
	int ls=t[u].ls,rs=t[u].rs;
	for(int i=0;i<dp[ls].size();i++)mxl[i]=dp[ls][i].val;
	for(int i=0;i<dp[rs].size();i++)mxr[i]=dp[rs][i].val;
	mxl[dp[ls].size()]=mxr[dp[rs].size()]=inf;
	for(int i=dp[ls].size()-1;i>=1;i--)mxl[i-1]=min(mxl[i-1],mxl[i]);
	for(int i=dp[rs].size()-1;i>=1;i--)mxr[i-1]=min(mxr[i-1],mxr[i]);
	for(int i=dp[ls].size()-1,l=dp[rs].size()-1;i>=0;i--){
		if(dp[ls][i].id<=mi[rs]){ct[dp[ls][i].id]=dp[ls][i].val;continue;}
		while(dp[rs][l].id>dp[ls][i].id&&l>=0)l--;
		int cx=mxr[l+1];
		cp[u].push_back((trp){dp[ls][i].id,cx+dp[ls][i].val,dp[ls][i].val});
		ct[dp[ls][i].id]=min({cx+dp[ls][i].val,t[u].val+dp[ls][i].val,inf});
	}
	for(int i=dp[rs].size()-1,l=dp[ls].size()-1;i>=0;i--){
		if(dp[rs][i].id<=mi[ls]){ct[dp[rs][i].id]=dp[rs][i].val;continue;}
		while(dp[ls][l].id>dp[rs][i].id&&l>=0)l--;
		int cx=mxl[l+1];
		cp[u].push_back((trp){dp[rs][i].id,cx+dp[rs][i].val,dp[rs][i].val});
		ct[dp[rs][i].id]=min(inf,cx+dp[rs][i].val);
	}
	for(int l=0,r=0;l<dp[ls].size()||r<dp[rs].size();){
		if(r>=dp[rs].size())dp[u].push_back((node){dp[ls][l].id,ct[dp[ls][l].id]}),l++;
		else if(l>=dp[ls].size())dp[u].push_back((node){dp[rs][r].id,ct[dp[rs][r].id]}),r++;
		else {
			if(dp[ls][l].id<dp[rs][r].id)dp[u].push_back((node){dp[ls][l].id,ct[dp[ls][l].id]}),l++;
			else dp[u].push_back((node){dp[rs][r].id,ct[dp[rs][r].id]}),r++;
		}
	}
}
void fz(int u,int pz,int pos,int v){
	if(!t[u].ls){
		ans.push_back(t[u].val);
		return;
	}
	int x=0;
	for(int i=dp[u].size()-1;i>=0;i--){
		if(dp[u][i].id>pos){
			if(k-(dp[u][i].val-pz-v)>=0){
				k-=(dp[u][i].val-pz-v);
				x=dp[u][i].id;
				break;
			}
		}
		else{
			if(k-(dp[u][i].val-pz)>=0){
				k-=(dp[u][i].val-pz);
				x=dp[u][i].id;
				break;
			}
		}
	}
	ans.push_back(x);
	int p=jl[x];
	while(p!=u){
		int c=t[p].fa,f=(t[c].rs==p);
		int v1=0,v2=-1,v3=0;
		for(auto i:dp[c]){
			if(i.id==x){
				v1=i.val;
				break;
			}
		}
		for(auto i:cp[c]){
			if(i.id==x){
				v2=i.v1;v3=i.v2;
				break;
			}
		}
		if(!f){     //情况二
			if(v2==-1)fz(t[c].rs,0,0,0);
			else{
				if(v1==v2)fz(t[c].rs,v2-v3,0,0);
				else fz(t[c].rs,0,x,t[c].val);
			}
		}
		else{   //情况一
			if(v2==-1)fz(t[c].ls,0,0,0);
			else fz(t[c].ls,v2-v3,0,0);
		}
		p=t[p].fa;
	}
}
void work(){
	ans.clear();
	for(int i=1;i<(1<<n+1);i++)dp[i].clear(),cp[i].clear();
	cin>>n>>k;
	for(int i=1;i<(1<<n);i++){
		t[i].ls=(i<<1),t[i].rs=(i<<1|1);
		t[t[i].ls].fa=i,t[t[i].rs].fa=i;
		cin>>t[i].val;
	}
	for(int i=(1<<n);i<(1<<n+1);i++){
		cin>>t[i].val;
		jl[t[i].val]=i;
		t[i].ls=t[i].rs=0;
	}
	prep(1);
	dfs(1);
	fz(1,0,0,0);
	for(auto i:ans)cout<<i<<' ';
	cout<<'\n';
	return;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>T;
	while(T--)work();
	return 0;
}
```
