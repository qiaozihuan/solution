## 思路

题目问最少时间，直接做是困难的，观察到显然具有单调性（若时间 $t$ 行，则时间 $t+1$ 显然一定行）。考虑**二分**转换为判定性问题。

显然让所有军队在时间限制内尽可能地向根节点跳，以此来控制更多的叶子节点。如果能跳到根节点就先在根节点的子节点上待着（根节点不能驻扎军队）。这一步用**树上倍增优化**可以做到 $m\log n$ 级别。

然后在所有军队都暂时安置了之后遍历整棵树找哪些节点还没有被封锁。只找这样的节点组成的子树中的根节点，显然封锁了这样的结点之后其他的也都封锁了。

对于需要被封锁的节点，如果有军队驻扎在那里，那么对于所有军队中剩余时间最少的军队驻扎在那里是最优的。

最后对于剩下的未封锁节点和空闲的军队排序过后**双指针**一一对应即可。

## 代码

并没有删调试语句，如果还不懂可以对照样例输出信息进行加深理解。

```cpp
#include<bits/stdc++.h>
#define int long long 
using namespace std;
int n,q,u_,v_,w_,l,r,p1,p2,ans,mid,cl,sl,snl,stim[300010],sneed[300010],ar[300010],dep[300010],dp[300010][25],cost[200010][25];
bool flag[300010],need[300010];
struct mobile{
	int sont;
	int tim;
}c[300010];
bool cmp(mobile t1,mobile t2){
	return t1.tim<t2.tim;
}
struct node{
	int to;
	int w;
};
vector<node> v[300010];
void st_dfs(int now,int pre){//倍增表 
	dep[now]=dep[pre]+1;
	dp[now][0]=pre;
	for(int i=1;i<=16;i++){
		dp[now][i]=dp[dp[now][i-1]][i-1];
		cost[now][i]=cost[now][i-1]+cost[dp[now][i-1]][i-1];
	}
	for(int i=0;i<v[now].size();i++){
		if(v[now][i].to!=pre){
			cost[v[now][i].to][0]=v[now][i].w;
			st_dfs(v[now][i].to,now);
		}
	}
}
bool leaf_down(int now){
	if(flag[now]==true) return true;
	bool is=false;
	for(int i=0;i<v[now].size();i++){
		if(dep[v[now][i].to]<dep[now]) continue;
		is=true;
		if(leaf_down(v[now][i].to)==false) return false;
	}
	return is;
}
bool check(int t){
	int tmp,len;
	for(int i=1;i<=n;i++) flag[i]=need[i]=false;
	cl=0;
	for(int i=1;i<=q;i++){
		tmp=ar[i],len=0;
		for(int j=16;j>=0;j--){
			if(dp[tmp][j]>1&&len+cost[tmp][j]<=t){
				len+=cost[tmp][j];
				tmp=dp[tmp][j];
			}
		}
		if(dp[tmp][0]==1&&len+cost[tmp][0]<=t){
			c[++cl].sont=tmp;
			c[cl].tim=t-len-cost[tmp][0];
		}
		else flag[tmp]=true;
//		cout<<tmp<<" ";
//		if(dp[tmp][0]>1||(dp[tmp][0]==1&&len+cost[tmp][0]>=t)){
//			flag[tmp]=true;
//			cout<<tmp<<"\n";
//		}
//		else{
//			c[++cl].sont=tmp;
//			c[cl].tim=t-len-cost[tmp][0];
//			cout<<tmp<<" "<<t-len-cost[tmp][0]<<"\n";	
//		}
	}
	for(int i=0;i<v[1].size();i++){
		need[v[1][i].to]=(leaf_down(v[1][i].to)==false?true:false);
//		if(need[v[1][i].to]==true){
//			cout<<v[1][i].to<<" ";
//		}
	}
//	return false;
	sort(c+1,c+1+cl,cmp);
	sl=0;
	for(int i=1;i<=cl;i++){
		if(need[c[i].sont]==true&&c[i].tim<cost[c[i].sont][0]){
			need[c[i].sont]=false;
		}
		else{
			stim[++sl]=c[i].tim;	
		}
	}
	for(int i=0;i<v[1].size();i++){
//		need[v[1][i].to]=(leaf_down(v[1][i].to)==true?false:true);
//		if(need[v[1][i].to]) cout<<v[1][i].to<<"\n";
	}
//	return false;
	snl=0;
	for(int i=0;i<v[1].size();i++){
		if(need[v[1][i].to]==true){
			sneed[++snl]=cost[v[1][i].to][0];	
		}
	}
//	for(int i=1;i<=snl;i++){
//		cout<<sneed[i]<<" ";
//	}
//	return false;
	if(sl<snl){
		return false;
	}
	sort(stim+1,stim+1+sl);
	sort(sneed+1,sneed+1+snl);
	p1=p2=1;
	while(p1<=sl&&p2<=snl){
		if(stim[p1]>=sneed[p2]) p2++;
		p1++;
	}
	if(p2>snl) return true;
	return false;
}
void in(){//输入 
	scanf("%lld",&n);
	int u_,v_,w_;
	for(int i=1;i<=n-1;i++){
		scanf("%lld%lld%lld",&u_,&v_,&w_);
		v[u_].push_back({v_,w_});
		v[v_].push_back({u_,w_});
	}	
	scanf("%lld",&q);
	for(int i=1;i<=q;i++){
		scanf("%lld",&ar[i]);
	}
}
void solve(){
	st_dfs(1,0);
	l=0,r=5e14,ans=-1;
	while(l<=r){
		mid=(l+r)/2;
		if(check(mid)){
			ans=mid;
			r=mid-1;
		}
		else l=mid+1;
	}
	printf("%lld",ans);
}
signed main(){
	in();
	solve();
	return 0;
}
```
