[$\text{Link}$](https://www.luogu.com.cn/problem/P10992)

怎么题解区全是同一种哈希方法，感觉那个完全想不到啊。

## 思路
直接最优化有点难，二分答案，问题变成了如何 check 是否有长度为 $k$ 的满足题目条件的串。

考虑哈希，大概思路是，对于每个颜色的点单独算出一个哈希值，然后将所有颜色的排名定义为它在当前子串出现的第一个位置的排名。给每个排名映射到一个较大的随机数上，整个子串的哈希值就是所有颜色的哈希值乘上排名的映射值之和。

我们每次只会删掉区间第一个数然后往后加一个数，单词 check 可以做到 $O(n|\Sigma|)$ 的时间修改排名。

然后考虑如何设计每个颜色的哈希。我们要滑动一个长度为 $k$ 的窗口，所以哈希需要能快速修改。想一下题目同构的定义，哈希应该和子串内的下标有关，考虑维护颜色 $c$ 的哈希值 $\sum_{i=l,s_i=c}^{l+k-1} (i-l+1)^3$。只要存一下所有位置的 $0$ 到 $3$ 次方之和就可以 $O(1)$ 修改。

拿个哈希表存 $s$ 串里面子串的哈希值，$t$ 串到哈希表里面查询就能判断是否合法了。

时间复杂度 $O(n |\Sigma|\log n)$。

## Code
```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
#define ull unsigned long long
#define pb emplace_back
using namespace std;
using namespace __gnu_pbds;
const int N=1e5+10;
mt19937_64 rnd(time(0));
int n,m,pos[26],a[N],b[N],p[26],rk[26];
ull pri[26],sum3[26],sum2[26],sum1[26],cnt[26];
string s,t;
deque<int>vec[26];
gp_hash_table<ull,bool>mp;
inline ull hashs(){
	ull res=0;
	for(int i=0;i<26;++i)res+=sum3[p[i]]*pri[i]+sum2[p[i]];
	return res;
}
inline bool check(int k){
	for(int i=0;i<26;++i)vec[i].clear();
	for(int i=0;i<26;++i)pos[i]=1e9;
	fill(sum3,sum3+26,0);
	fill(sum2,sum2+26,0);
	fill(sum1,sum1+26,0);
	fill(cnt,cnt+26,0);
	for(int i=0;i<26;++i)p[i]=rk[i]=i;
	mp.clear();
	for(int i=1;i<=k;++i){
	  vec[a[i]].pb(i);
	  sum3[a[i]]+=1ull*i*i*i;
	  sum2[a[i]]+=1ull*i*i;
	  sum1[a[i]]+=i;
	  ++cnt[a[i]];
	  pos[a[i]]=min(pos[a[i]],i);
	  for(int j=rk[a[i]];j>0;--j){
		if(pos[p[j]]<pos[p[j-1]]){
		  swap(p[j],p[j-1]);
		  rk[p[j]]=j;
		  rk[p[j-1]]=j-1;
		}
	  }
	}
	mp[hashs()]=1;
	for(int i=2;i+k-1<=n;++i){
	  for(int j=0;j<26;++j){
		sum3[j]=sum3[j]-3ull*sum2[j]+3ull*sum1[j]-cnt[j];
		sum2[j]=sum2[j]-2ull*sum1[j]+cnt[j];
		sum1[j]-=cnt[j];
	  }
	  vec[a[i+k-1]].pb(i+k-1);
	  pos[a[i+k-1]]=min(pos[a[i+k-1]],i+k-1);
	  ++cnt[a[i+k-1]];
	  sum1[a[i+k-1]]+=k;
	  sum2[a[i+k-1]]+=1ull*k*k;
	  sum3[a[i+k-1]]+=1ull*k*k*k;
	  for(int j=rk[a[i+k-1]];j>0;--j){
		if(pos[p[j]]<pos[p[j-1]]){
		  swap(p[j],p[j-1]);
		  rk[p[j]]=j;
		  rk[p[j-1]]=j-1;
		}
	  }
	  vec[a[i-1]].pop_front();
	  if(vec[a[i-1]].empty())pos[a[i-1]]=1e9;
	  else pos[a[i-1]]=vec[a[i-1]].front();
	  --cnt[a[i-1]];
	  for(int j=rk[a[i-1]];j<25;++j){
		if(pos[p[j]]>pos[p[j+1]]){
		  swap(p[j],p[j+1]);
		  rk[p[j]]=j;
		  rk[p[j+1]]=j+1;
		}
	  }
	  mp[hashs()]=1;
	}
	for(int i=0;i<26;++i)vec[i].clear();
	for(int i=0;i<26;++i)pos[i]=1e9;
	fill(sum3,sum3+26,0);
	fill(sum2,sum2+26,0);
	fill(sum1,sum1+26,0);
	fill(cnt,cnt+26,0);
	for(int i=0;i<26;++i)p[i]=rk[i]=i;
	for(int i=1;i<=k;++i){
	  vec[b[i]].pb(i);
	  sum3[b[i]]+=1ull*i*i*i;
	  sum2[b[i]]+=1ull*i*i;
	  sum1[b[i]]+=i;
	  ++cnt[b[i]];
	  pos[b[i]]=min(pos[b[i]],i);
	  for(int j=rk[b[i]];j>0;--j){
		if(pos[p[j]]<pos[p[j-1]]){
		  swap(p[j],p[j-1]);
		  rk[p[j]]=j;
		  rk[p[j-1]]=j-1;
		}
	  }
	}
	if(mp.find(hashs())!=mp.end())return 1;
	for(int i=2;i+k-1<=m;++i){
	  for(int j=0;j<26;++j){
		sum3[j]=sum3[j]-3ull*sum2[j]+3ull*sum1[j]-cnt[j];
		sum2[j]=sum2[j]-2ull*sum1[j]+cnt[j];
		sum1[j]-=cnt[j];
	  }
	  vec[b[i+k-1]].pb(i+k-1);
	  pos[b[i+k-1]]=min(pos[b[i+k-1]],i+k-1);
	  ++cnt[b[i+k-1]];
	  sum1[b[i+k-1]]+=k;
	  sum2[b[i+k-1]]+=1ull*k*k;
	  sum3[b[i+k-1]]+=1ull*k*k*k;
	  for(int j=rk[b[i+k-1]];j>0;--j){
		if(pos[p[j]]<pos[p[j-1]]){
		  swap(p[j],p[j-1]);
		  rk[p[j]]=j;
		  rk[p[j-1]]=j-1;
		}
	  }
	  vec[b[i-1]].pop_front();
	  if(vec[b[i-1]].empty())pos[b[i-1]]=1e9;
	  else pos[b[i-1]]=vec[b[i-1]].front();
	  --cnt[b[i-1]];
	  for(int j=rk[b[i-1]];j<25;++j){
		if(pos[p[j]]>pos[p[j+1]]){
		  swap(p[j],p[j+1]);
		  rk[p[j]]=j;
		  rk[p[j+1]]=j+1;
		}
	  }
	  if(mp.find(hashs())!=mp.end())return 1;
	}
	return 0;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	for(int i=0;i<26;++i)pri[i]=rnd();
	cin>>s>>t;
	n=s.size(),m=t.size();
	for(int i=1;i<=n;++i)a[i]=s[i-1]-'a';
	for(int i=1;i<=m;++i)b[i]=t[i-1]-'a';
	int l=1,r=min(n,m);
	while(l<=r){
	  int mid=(l+r)>>1;
	  if(check(mid))l=mid+1;
	  else r=mid-1;
	}
	cout<<r<<"\n";
	return 0;
}
```
