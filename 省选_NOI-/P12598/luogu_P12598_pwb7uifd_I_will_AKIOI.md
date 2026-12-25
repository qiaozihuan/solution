上课时偷偷摸鱼来打的，一不小心通过了。

考虑莫队，因为他能很好的维护区间数字出现次数和 $c(x)$。注意到满足 $c(x)>0$ 的 $x$ 的取值只有 $\sqrt{n}$ 个，因此想到在莫队指针移动过程中，使用一个 set 暴力维护每个满足 $c(x)>0$ 的 $x$ 的取值。时间复杂度 $O(q\sqrt n\log n)$，难以通过。

### 优化 1

我们可以在此基础上考虑类似根号分治做法。

+ 对于 $x\le \sqrt n$ 的部分，我们可以直接枚举 $x$ 取最大值，时间复杂度 $O(q\sqrt n)$；

+ 对于 $x>\sqrt n$ 的部分，出现次数 $>\sqrt n$ 的数 $<\sqrt n$ 个，因此开 set 暴力维护就行。注意 set 里面元素也不超过 $\sqrt n$ 个，因此时间复杂度是 $O(q\sqrt n \log \sqrt n)$。最后遍历 set 取最大值。

也就是说，我们把 $x\le \sqrt n$ 的部分从用 set 维护变成了枚举 $x$，优化了时间复杂度，已经足以通过。

```cpp
#include<bits/stdc++.h>
#define N 200005
using namespace std;
struct Data{int l,r,num;}w[N];
int n,m,l,r,block,maxx,a[N],res[N],vis[N],cnt[N];
set<int>s;
bool cmp(Data x,Data y)
{
	if(x.l/block!=y.l/block) return x.l<y.l;
	if((x.l/block)&1) return x.r<y.r;
	return x.r>y.r;
}
void add(int x)
{
	if(vis[x]>block&&cnt[vis[x]]==1) s.erase(vis[x]);
	cnt[vis[x]]--;
	vis[x]++;
	if(vis[x]>block&&cnt[vis[x]]==0) s.insert(vis[x]);
	cnt[vis[x]]++;
	return;
}
void del(int x)
{
	if(vis[x]>block&&cnt[vis[x]]==1) s.erase(vis[x]);
	cnt[vis[x]]--;
	vis[x]--;
	if(vis[x]>block&&cnt[vis[x]]==0) s.insert(vis[x]);
	cnt[vis[x]]++;
	return;
}
int main()
{
	ios::sync_with_stdio(0);
	cin>>n>>m;
	block=sqrt(n);
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=m;i++) cin>>w[i].l>>w[i].r,w[i].num=i;
	cnt[0]=n;
	sort(w+1,w+m+1,cmp);
	for(int i=1;i<=m;i++)
	{
		while(w[i].l<l) add(a[--l]);
		while(w[i].r>r) add(a[++r]);
		while(w[i].l>l) del(a[l++]);
		while(w[i].r<r) del(a[r--]);
		maxx=0;
		for(int j=0;j<=block;j++) maxx=max(maxx,j*cnt[j]);
		for(int now:s) maxx=max(maxx,now*cnt[now]);
		res[w[i].num]=maxx;
	}
	for(int i=1;i<=m;i++) cout<<res[i]<<"\n";
	return 0;
}
```

### 优化 2

在优化 1 的基础上，我们发现 set 需要进行 $q\sqrt n$ 次加入和删除，但是只需要遍历 $q$ 次。因此我们可以把 set 换成 vector，再开一个数组维护每个数字被删的次数，最后遍历时统一删除。可以把时间复杂度优化到 $O(q\sqrt n)$。

```cpp
#include<bits/stdc++.h>
#define N 200005
using namespace std;
struct Data{int l,r,num;}w[N];
int n,m,l,r,block,maxx,a[N],res[N],vis[N],cnt[N],out[N];
vector<int>in;
bool cmp(Data x,Data y)
{
	if(x.l/block!=y.l/block) return x.l<y.l;
	if((x.l/block)&1) return x.r<y.r;
	return x.r>y.r;
}
void add(int x)
{
	if(vis[x]>block&&cnt[vis[x]]==1) out[vis[x]]++;
	cnt[vis[x]]--;
	vis[x]++;
	if(vis[x]>block&&cnt[vis[x]]==0) in.push_back(vis[x]);
	cnt[vis[x]]++;
	return;
}
void del(int x)
{
	if(vis[x]>block&&cnt[vis[x]]==1) out[vis[x]]++;
	cnt[vis[x]]--;
	vis[x]--;
	if(vis[x]>block&&cnt[vis[x]]==0) in.push_back(vis[x]);
	cnt[vis[x]]++;
	return;
}
int main()
{
	cin>>n>>m;
	block=sqrt(n);
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=m;i++) cin>>w[i].l>>w[i].r,w[i].num=i;
	cnt[0]=n;
	sort(w+1,w+m+1,cmp);
	for(int i=1;i<=m;i++)
	{
		while(w[i].l<l) add(a[--l]);
		while(w[i].r>r) add(a[++r]);
		while(w[i].l>l) del(a[l++]);
		while(w[i].r<r) del(a[r--]);
		maxx=0;
		for(int j=0;j<=block;j++) maxx=max(maxx,j*cnt[j]);
		vector<int>tmp;
		for(int now:in)
		{
			if(!out[now]) maxx=max(maxx,now*cnt[now]),tmp.push_back(now);
			else out[now]--;
		}
		in=tmp;
		res[w[i].num]=maxx;
	}
	for(int i=1;i<=m;i++) cout<<res[i]<<"\n";
	return 0;
}
```
