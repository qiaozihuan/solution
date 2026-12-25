可恶的强制在线……

能够发现对于每一个插入的 $x$，如果它大于 $c$，那肯定先将它对 $c$ 取模再处理肯定是没有问题的，
那题目中所说的保证在插入 $x$ 前，集合 $S$ 中不包含 $x$ 就没有用了，因为虽然集合中 $x$ 之间互不相等，
但 $x \bmod c$ 并不保证互不相等。（但感觉这些都是废话）

那么现在集合里的元素都是小于 $c$ 的了，那么从集合里取两个数相加就只有两种结果，要么大于等于 $c$，要么还是小于 $c$。
下面我们假设从集合中取得两个数分别为 $a$ 和 $b$，集合中的数用 $x$ 表示。

- $a+b \lt c$ 时，那么对于集合中每一个数肯定要找一个小于 $c-x$ 的最大的数。
- $a+b \geq c$ 时，又因为集合中的数都小于 $c$，所以 $a+b \lt 2 \times c$，那么对于集合中每一个数肯定要找一个最大的且与 $x$ 不同的数。

但我们再想一想就能发现这种可能一定是要选集合里最大的两个数，因为对于集合里任意两个数都小于 $2 \times c$，而这两个数相加又大于 $c$，所以选集合里两个最大的数一定是正确的。

那我们对于每一个集合里的数就要找小于 $c-x$ 的最大的数就行了，这很容易想到用 set 处理。

那就处理就行了呗，细节看代码。（细节好像还不是很少） 

```cpp
#include<iostream>
#include<algorithm>
#include<cstring>
#include<cmath>
#include<vector>
#include<queue>
#include<stack>
#include<unordered_map>
#include<set>

using namespace std;

inline int read()
{
    int x=0;
	char c=getchar();
    
	while(c<'0'||c>'9') c=getchar();
    while(c>='0'&&c<='9'){
		x=x*10+(c-'0');
		c=getchar();
	}
	
    return x;
}// 快读 

int n;
int c;

multiset<int> S;
// 集合 S
// multiset 就是不去重的 set 

struct que
{
	int a,b;
	int s;
	bool operator<(const que& a)const
	{
		return a.s>s;
	}
};
priority_queue<que> ans;
// 这个用来存 a+b<c 的 a+b 的和 

unordered_map<int,int> vis;
// 用来存 x%c 在集合中的个数
// unordered_map 要比 map 要快，原理想知道自己去网上搜 

void add1(int x)
{
	int a=x;
	vis[a]++;
	S.insert(a);
	
	return ;
}// 将 x%c 放入集合里，没什么好说的 

void add2(int x)
{
	int a=x;
	int p=c-a;
	auto it=S.lower_bound(p);
	// set 二分找第一个大于等于 p 的数，前一个数就是小于 p 且最大的数 
	// 注意 lower_bound 返回的是迭代器 
	if(it!=S.begin())
	{
		it--;
		int b=*it;
		if(a==b&&vis[b]==1)
		{
			if(it==S.begin()) return ;
			it--;
			b=*it;
		}// 因为当前的 x 已经加入到 S 里面，所以要再向前找一个数 
		int s=a+b;
		if(s>=c) s%=c;
		// 这个地方要取模，但好像不知道为什么 
		ans.push({a,b,s});
	}// 因为要找前一个数，所以二分找到的不能是最前面的素 
	
	return ;
}// 对于集合里的数，找小于 c-x 的最大的数

int ask()
{
	int a=*prev(S.end());
	// 集合里最后一个数，也就是最大的数，相当于 *prev(S.end(),1)
	int b=*prev(S.end(),2);
	// 集合里倒数第二个数，也就是次大的数 
	int s=a+b;
	if(s>=c) s%=c;
	// 注意取模 
	
	return s;
}// 选集合里最大的两个数，求 a+b 

void del(int x)
{
	int a=x;
	auto it=S.find(a);
	
	S.erase(it);
	vis[a]--;
	
	while(!ans.empty()&&(!vis[ans.top().a]||!vis[ans.top().b]||(ans.top().a==ans.top().b&&vis[ans.top().a]<2)))
	{
		int b=ans.top().a;
		int c=ans.top().b;
		
		if(c!=a&&vis[c]) add2(c);
		else if(b!=a&&vis[b]) add2(b);
		// 因为另一个数已经被删了，所以当前这个数要重新配对 
		ans.pop();
	}// 判断 ans 里的两个数是否都在集合里，要注意两个数相等都为情况 
	if(vis[a]) add2(a);
	
	return ;
}

int lastans=0;

int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);

	n=read();
	c=read();
	
	while(n--)
	{
		int op;
		op=read();
		
		int x;
		x=read();
		x^=lastans;
		// 异或上次答案 
		if(x>=c) x%=c;
		// 先取模，减少后面取模次数 
		
		if(op==1) add1(x),add2(x);
		else del(x);
		
		if(S.size()<2)
		{
			cout<<"EE\n";
			lastans=0;
		}// 集合里的数少于两个肯定不可行 
		else
		{
			int Ans=ask();
			if(!ans.empty()) Ans=max(Ans,ans.top().s);
			cout<<Ans<<"\n";
			lastans=Ans;
		}// 选最大的输出 
	}
	
	return 0;
}
```
