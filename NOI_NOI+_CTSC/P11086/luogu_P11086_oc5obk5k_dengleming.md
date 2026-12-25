[P11086 [ROI 2019] 机器人高尔夫 (Day 2)](https://www.luogu.com.cn/problem/P11086)

设 $dp_{i,j}$ 表示从点 $(i,j)$ 开始走的答案。

#### 考虑只有一个球洞的情况：
设球洞为 $(x,y)$ 价值为 $v$，对于每一个点 $(i,j)$ 如果 $(i,j)$ 不是在球洞的左上角，也就是 $(i,j),(i-1,j-1),(i-2,j-2),(i-3,j-3)......$ 那么 $dp_{i,j}=0$ 否则 $dp_{i,j}=v$。因为如果起点在球洞的这一条左上斜线上，那么就可以一直往右下 $45^。$走斜线走到这个洞。

所以这个洞会决定从这个洞 $45^。$往左上的所有点的答案，它们都是 $v$。

#### 当有多个洞时：

记每一条斜线的编号为 $x-y$ 也就是横坐标减纵坐标。

对于一个点 $(x-y)$，它所在的斜线的编号 $d=x-y$ 如果在斜线编号为 $d\pm 2$ 的斜线上都有洞的话，这个点的答案可能就不是它所在的斜线的洞的大小了，它可能最终会走到 $d\pm 2$ 的洞里，这个可以画图理解。

由于这个性质，要把 $d$ 为奇数的斜线分为一组，为偶数的分为一组，因为 $d\pm 2$ 和 $d$ 的奇偶性是相同的。要分开处理。

所以不需要枚举每一个 $(x,y)$ 处理，只需要处理每一个洞，并一次性加上它左上这一段的答案就行了。

#### 细节

如果是 $a$ 负数，想判奇偶时，不要这么写：
```cpp
a%2==1
```
应写:
```cpp
(a&1)==1
```


::::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const long long MOD=998244353;
long long v,n,m,k,xx,yy,c,ans;
map<pair<long long,long long>,long long>ok,qu;
vector<pair<long long,long long>>pos;
bool cmp(pair<long long,long long>x,pair<long long,long long>y){
	return x>y; 
}
unordered_map<long long,long long>dp,pre;
void solve(bool jo){
	dp.clear();
	pre.clear();
	for(auto p:pos){
		long long x=p.first;
		long long y=p.second;
		long long v=x-y;
		if((v&1)==jo&&pre.count(v))ans=(ans%MOD+dp[v]*(pre[v]-x)%MOD+MOD)%MOD;
		if(ok.count({x,y}))dp[v]=ok[{x,y}];
		else{
			if((v&1)==jo){//当前是先手 
				dp[v]=min(dp[v-1],dp[v+1]);
			}else dp[v]=max(dp[v-1],dp[v+1]);//是后手 
		}
		pre[v]=x;
	}
	for(auto p:dp){//p.first是斜线编号 v  
		long long v=p.first;
		if((v&1)==jo){
			ans=(ans%MOD+p.second*min(pre[v],pre[v]-v)%MOD+MOD)%MOD;
			//min(pre[v],pre[v]-v)就是看是横坐标 x 小还是纵坐标 y 小 
		}
	}
}
int main(){
	scanf("%lld%lld%lld",&n,&m,&k);
	for(long long i=1;i<=k;i++){
		scanf("%lld%lld%lld",&xx,&yy,&c);
		ok[{xx,yy}]=c;
		for(long long l=0;l<=2;l++){
			for(long long r=0;r<=2-l;r++){
				if(xx-l>0&&yy-r>0){
					if(qu.count({xx-l,yy-r}))continue;
					qu[{xx-l,yy-r}]=1;			
					pos.push_back({xx-l,yy-r});
				}
			}
		}
	}
	sort(pos.begin(),pos.end(),cmp);
	solve(0);
	solve(1);
	printf("%lld",ans%MOD);
	return 0;
}
```
::::
