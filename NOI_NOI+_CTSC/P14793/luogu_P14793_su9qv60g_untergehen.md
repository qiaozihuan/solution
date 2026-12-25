SAM ，太神奇了。

是线性的。

首先离散化 token。

考虑题目中的式子。对于一段上下文，我们设 token $i$ 作为下一个出现的次数为 $d_i$，我们分配的概率为 $p_i$。\
使用感性理解，看名字猜，手模，数值方法或者拉格朗日乘数法等方式得到最值的条件为 $p_i=\frac{d_i}{\sum{d}}$。

考虑我们如何得到这样的（上下文 - 下一个 token） 对。

首先考虑上下文长度 = $k$ 的情况。\
我们考虑使用伪广义 SAM。用特殊字符将串连起来跑 SAM。\
对于一个 endpos 等价类。我们将它经过了特殊字符的部分去掉。（这一步可以通过记录其拥有的任意一个 endpos 做到）\
我们考虑对与整个等价类的（SAM 上的）转移是一致的。（转移也就是下一个 token 的可能值）我们枚举转移，可以得知转移后的等价类拥有几个由 LLM 生成的 endpos。也就可以得到 $d_i$。设该等价类有效长度为 $[l,r]$。则其对 $k\in[l,r]$ 均有相同的贡献，简单处理即可。

其次是上下文长度 < $k$ 的情况。这种情况只会在每个串的开头出现。我们使用哈希表存储 $f_{i,j,k}$ 表示前 $i$ 个 token 作为上下文，上下文哈希值为 $j$，下一个 token 为 $k$ 的出现次数。对于长度为 $i$ 的前缀，其会对 $k>i$ 的位置均产生贡献，简单处理即可。

分析复杂度，全部使用哈希表。建 SAM 和转移边数量均为 $\mathcal{O}(n+m)$，那么总复杂度也是这个。

:::info[代码中开的 map]
```
#include<bits/stdc++.h>
#define N 800005
using namespace std;
namespace shan{
	typedef long long ll;
	struct node_t{
		unordered_map<int,int>h;
		int len,fat;
	}t[N];
	vector<int>to[N];
	int tot_node,lst;
	int push_back(int c){
		int x=lst;
		int i=++tot_node;
		t[i].len=t[x].len+1;
		while(x!=-1&&!t[x].h.count(c))
			t[x].h[c]=i,x=t[x].fat;
		if(x!=-1){
			int it=t[x].h[c];
			if(t[it].len==t[x].len+1){
				t[i].fat=it;
			}else{
				int itt=++tot_node;
				t[itt].len=t[x].len+1;
				t[itt].h=t[it].h;
				t[itt].fat=t[it].fat;
				while(x!=-1&&t[x].h[c]==it)
					t[x].h[c]=itt,x=t[x].fat;
				t[i].fat=t[it].fat=itt;
			}
		}
		lst=i;
		return i;
	}
	map<string,int>mp;
	int at[N],n,m;
	int isl[N],rid[N];
	int siz[N],fir[N];
	void dfs(int x){
		for(auto it:to[x]){
			dfs(it);
			siz[x]+=siz[it];
			fir[x]=min(fir[x],fir[it]);
		}
	}
	double ans[N];
#define mod 998244353
	int p[N],ids[N];
	map<int,map<int,int>>mps[N];
	signed main(){
		t[0].fat=-1;p[0]=1;
		for(int i=1;i<=3e5;i++)
			p[i]=p[i-1]*19270817ll%mod;
		cin>>n;
		int tot_ch=1,vi=0,mt=0;
		for(int i=1;i<=n;i++){
			cin>>m;string s;
			mt=max(mt,m);
			for(int j=1;j<=m;j++){
				cin>>s;
				if(!mp.count(s))mp[s]=++tot_ch;
				ids[j]=mp[s];
				vi++,at[vi]=push_back(ids[j]);
				rid[vi]=j;
				
			}
			cin>>s;
			for(int j=1;j<=m;j++)
				isl[vi-m+j]=s[j-1]=='L';
			int hs=0;
			for(int j=1;j<=m;j++){
				if(s[j-1]=='L')
					mps[j][hs][ids[j]]++;
				hs=(hs+(ll)p[j]*ids[j])%mod;
			}
			vi++;at[vi]=push_back(1);
		}
		for(int i=1;i<=mt;i++){
			for(const auto &j:mps[i]){
				int sum=0;for(auto k:j.second)sum+=k.second;
				assert(sum);
				double me=0;
				for(auto k:j.second)
					me+=-k.second*log2((double)k.second/sum);
				ans[i+1]+=me;
			}
		}
		for(int i=1;i<=tot_node;i++)fir[i]=1e9;
		for(int i=1;i<=vi;i++){
			fir[at[i]]=i;
			if(isl[i])siz[at[i]]++;
		}
		for(int i=1;i<=tot_node;i++)
			to[t[i].fat].push_back(i);
		dfs(0);
		int sum=0;
		for(const auto &j:t[0].h){
			if(j.first==1)continue;
			sum+=siz[j.second];
		}
		double me=0;
		for(const auto &j:t[0].h){
			if(j.first==1)continue;
			if(siz[j.second])
				me+=-siz[j.second]*log2((double)siz[j.second]/sum);
		}
		ans[1]+=me;ans[2]-=me;
		
		for(int x=1;x<=tot_node;x++){
			int ml=min(t[x].len,rid[fir[x]]);
			if(ml<=t[t[x].fat].len)continue;
			int sum=0;
			for(const auto &j:t[x].h){
				if(j.first==1)continue;
				sum+=siz[j.second];
			}
			if(!sum)continue;
			double me=0;
			for(const auto &j:t[x].h){
				if(j.first==1)continue;
				if(siz[j.second])me+=-siz[j.second]*log2((double)siz[j.second]/sum);
			}
			ans[t[t[x].fat].len+2]+=me;
			ans[ml+2]-=me;
		}
		for(int i=1;i<=mt;i++){
			ans[i]+=ans[i-1];
			cout<<fixed<<setprecision(10)<<ans[i]<<'\n';
		}
		return 0;
	}
}
signed main(){
	ios::sync_with_stdio(false);cin.tie(0);
	shan::main();
	return 0;
}
/*
1
5
1 + 1 = 2
UUUUL
*/
```
:::
