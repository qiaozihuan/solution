~~在找莫队题写，结果居然没纯正莫队题解，特来写一发。~~

这道题可以将询问字符串前后缀转化成区间查询问题，想到此思路有很大部分是受此题启发： [P5268 [SNOI2017] 一个简单的询问](https://www.luogu.com.cn/problem/P5268)。

有兴趣的可以试着去尝试一下这道前置题。

## 处理方式
题面要求寻找每一次询问，前后缀能匹配上的那些字符串。

可以想到字符串可以按字典序排序的性质。对一个字符串序列 $S$ 按字典序排序后，符合前缀要求的那些字符串会形成一段连续的区间。

此时序列满足单调性，此时我们就可以二分找到符合要求的字符串的左右端点，举个例子：
找前缀为 'AB' 的字符串（此时已排好序）。

| pre | AB |
| :-----------: | :----------- |
| 1 | AA |
| 2 | AB |
| 3 | ABC |
| 4 | ACB |

满足前缀的字符串区间是 $[1,2]$。

- 如何寻找左端点？

按照上面序列，$S_1=$'AA'$<$'AB' 但从 $S_2=$ 'AB' 开始往右都大于等于前缀 'AB' 满足单调性。

(若前缀为字符串 $pre$)

所以遇到大于等于 $pre$ 的字符串就向左二分，否则向右。

- 如何寻找右端点？

同理，遇到小于 $pre$ 和前缀正好为 $pre$ 的字符串就向右二分，大于 $pre$ 向左二分就行。


 **至于后缀完全可以将字符串和后缀反转,然后后缀按照前缀的方法求就行。** 


------------

然后我们对于每一组询问会获得两个区间：$[l_1,r_1],[l_2,r_2]$。

**要注意，可能不会有能匹配上前缀或后缀的字符串，对这组询问要特殊处理，输出为0**

同时我们还要记录字符串原本输入时的编号，并且跟着字符串一起排序获得数组 $p_1,p_2$。$p_1[i]$ 表示排序过后的字符串 $s_i$ 原本的编号。$p_2[i]$ 表示排序过后的反转字符串 $s_i'$ 原本的编号。

然后这道题就变成了：求 $p_1$ 的 $[l_1,r_1]$ 和 $p_2$ 的 $[l_2,r_2]$ 中，有多少个值相同。

然后我们就可以请出莫队了。

## 莫队做法

莫队不适合同时维护两个区间，所以我们可以再转化一下问题。

我们定义 $v[n,m]$ 为 $p_1$ 的 $[1,n]$ 和 $p_2$ 的 $[1,m]$ 中，有多少个值相同。

那么答案就是
$$
	v[r_1,r_2]-v[l_1-1,r_2]-v[r_1,l_2-1]+v[l_1-1,l_2-1]
$$

将这四个值分开求，就可以进行正常的莫队维护了。

# Code
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e5+5;
string a[N],b[N];
int p1[N],p2[N];
struct Que
{
	int l1,r1,l2,r2;
}Q[N];int cnt=0;
bool cmp(int x,int y){return a[x]<a[y];}
bool cmp1(int x,int y){return b[x]<b[y];}
int l1,r1,l2,r2;
int n,m;
void find(string pre,string suf)
{
	int l=1,r=n;
	while(l<=r)
	{
		int mid=l+r>>1;
		if(a[mid]>=pre)
			l1=mid,r=mid-1;
		else
			l=mid+1;
	}
	l=1,r=n;
	while(l<=r)
	{
		int mid=l+r>>1;
		if(a[mid]<pre||a[mid].substr(0,pre.size())==pre)
			r1=mid,l=mid+1;
		else
			r=mid-1;
	}
	l=1,r=n;
	while(l<=r)
	{
		int mid=l+r>>1;
		if(b[mid]>=suf)
			l2=mid,r=mid-1;
		else
			l=mid+1;
	}
	l=1,r=n;
	while(l<=r)
	{
		int mid=l+r>>1;
		if(b[mid]<suf||b[mid].substr(0,suf.size())==suf)
			r2=mid,l=mid+1;
		else
			r=mid-1;
	}
}
namespace galfth
{
	const int maxn = 1e6+ 5;
	int n, blo, m, a[maxn], cnt1[maxn],cnt2[maxn], ans[maxn], res;
	int b[maxn]; 
	int p1[maxn],p2[maxn];
	struct Query {
		int id,flag, l, r;
		
		bool operator < (const Query &b) const {
			if (l / blo != b.l / blo)
				return l < b.l; 
			return l / blo % 2 ? r < b.r : r > b.r;
		}
		
	} query[maxn];
	void add(int op,int x)
	{
		if(!op)
		{
			cnt1[x]++;
			if(cnt2[x])res++;
		}
		else
		{
			cnt2[x]++;
			if(cnt1[x])res++;
		}
	}
	void del(int op,int x)
	{
		if(!op)
		{
			cnt1[x]--;
			if(cnt2[x])res--;
		}
		else
		{
			cnt2[x]--;
			if(cnt1[x])res--;
		}
	}
	void main(int _n,int _m,Que Q[],int _p1[],int _p2[])
	{
		n=_n,m=_m;
		blo=sqrt(n);
		for(int i=1;i<=n;i++)
			p1[i]=_p1[i],p2[i]=_p2[i];
		for(int i=0;i<4*m;i+=4)
		{
			
			int l1=Q[i/4].l1,r1=Q[i/4].r1,l2=Q[i/4].l2,r2=Q[i/4].r2;
			query[i]={i/4,0,r1,r2};
			query[i+1]={i/4,1,l1-1,r2};
			query[i+2]={i/4,2,l1-1,l2-1};
			query[i+3]={i/4,3,r1,l2-1};
		}
		sort(query,query+4*m);
		for (int i=0,l=0,r=0;i<m*4;i++)
		{
			while(l<query[i].l)l++,add(0,p1[l]);
			while(l>query[i].l)del(0,p1[l]),l--;
			while(r<query[i].r)r++,add(1,p2[r]);
			while(r>query[i].r)del(1,p2[r]),r--;
			if(query[i].flag%2)
				ans[query[i].id]-=res;
			else
				ans[query[i].id]+=res;
		}
		for(int i=0;i<m;i++)
			if(ans[i]==-1)//找不到有时候答案会是-1，应该和主函数Q设的初始值有关
				cout<<0<<endl;
			else
				cout<<ans[i]<<endl;
	}
}
signed main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	
	cin>>n>>m;
	for(int i=1;i<=n;i++)
	{
		cin>>a[i];
		b[i]=a[i];
		reverse(begin(b[i]),end(b[i]));
		p1[i]=i,p2[i]=i;
	}
	//转化部分
	sort(p1+1,p1+n+1,cmp);
	sort(p2+1,p2+n+1,cmp1);
	sort(a+1,a+n+1);
	sort(b+1,b+n+1);

	for(int i=0;i<m;i++)
	{
		string pre,suf;
		cin>>pre>>suf;
		reverse(begin(suf),end(suf));
		find(pre,suf);
		if(a[l1].substr(0,pre.size())!=pre||a[r1].substr(0,pre.size())!=pre||b[l2].substr(0,suf.size())!=suf||b[r2].substr(0,suf.size())!=suf)//特判找不到的情况
			Q[i]={0,0,0,0};
		else
			Q[i]={l1,r1,l2,r2};//形成符合莫队问题的区间
	}
	galfth::main(n,m,Q,p1,p2);//调用莫队
	return 0;
}
```
