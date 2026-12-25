# Solution

设 $l_i$ 表示对于命令 $i$ 能使其剧团成功出场的命令左边界，即 $l_i$ 为执行完 $[l,i)$ 的所有命令后 $a_i$ 可以出场中最大的 $l$。转移是显然的：$l_i=\displaystyle\max_{a_i\to a_j} l_j$，因为肯定走出边中 $l$ 更大的更优。当 $a_i\to 1$ 时初始化 $l_i=i$。

离线询问，从左往右扫询问右端点 $j$。若询问左端点为 $i$ 且前面存在命令 $k$ 使得 $l_k\ge i$，那么 $a_k$ 自然能出场（由 $l_i$ 的定义）。记 $s$ 为 $[i,j]$ 中能出场的个数，那么该区间答案为 $n-1-s$（因为 $i$ 一定能出场）。如何统计？树状数组维护区间加单点查即可。注意 $a$ 中会有重复元素，要记得去重（用类似 [P1972](/problem/P1972) 中离线树状数组的技巧）。

询问部分的复杂度已经控制在可接受的范围内了，现在的瓶颈为求 $l_i$ 的部分，每次暴力枚举出边复杂度是 $O(km)$ 的。

经典技巧：根号分治。

设置阈值 $M=\sqrt m$，若出边数量不大于 $M$ 则直接跑；否则这样的点数量不超过 $M$ 个，建反图用来顺推进行更新。复杂度就这样被平衡至 $O(k\sqrt m)$。

# Code

```cpp
#include<bits/stdc++.h>
inline int lowbit(int x){
	return x&-x;
}
int bit[200005];
int k;
inline void add(int x,int y){
	for(++x;x<=k;x+=lowbit(x))bit[x]+=y;
}
inline int ask(int x){
	static int res;res=0;
	for(++x;x;x^=lowbit(x))res+=bit[x];
	return res;
}
std::vector<int>v[200005],e[200005];
bool sig[200005];
int nxt[200005];
int l[200005];
std::vector<std::pair<int,int> >g[200005];
int ans[200005];
int lst[200005];
int a[200005];
int n,m,q,lim;
int main(){
	scanf("%*d%d%d%d%d",&n,&m,&k,&q);
	lim=sqrt(m);
	for(int x,y;m--;)
		scanf("%d%d",&x,&y),
		v[x].push_back(y),
		sig[x]|=y==1;
	for(int i=1;i<=n;++i)
		if(v[i].size()>lim)
			for(const int&j:v[i])
				e[j].push_back(i);
	for(int i=1;i<=k;++i){
		scanf("%d",&a[i]);
		if(sig[a[i]])l[i]=i;
		else if(v[a[i]].size()<=lim)
			for(const int&j:v[a[i]])
				l[i]=std::max(l[i],lst[j]);
		else l[i]=nxt[a[i]];
		lst[a[i]]=l[i];
		for(const int&j:e[a[i]])
			nxt[j]=std::max(nxt[j],l[i]);
	}
	for(int i=1,l,r;i<=q;++i)
		scanf("%d%d",&l,&r),
		g[r].emplace_back(l,i);
	memset(lst,0,sizeof(lst));
	for(int i=1;i<=k;++i){
		add(l[lst[a[i]]],1);add(l[i],-1);
		lst[a[i]]=i;
		for(const auto&j:g[i])
			ans[j.second]=n-1-ask(j.first-1);
	}
	for(int i=1;i<=q;++i)
		printf("%d\n",ans[i]);
	return 0;
}
```
