## 前言

模拟赛题目，![](https://cdn.luogu.com.cn/upload/image_hosting/esefld12.png) 导致 $78→
26$。

不过这题能场切的感觉水平相当高，就像行走的计算机一样。

我这个做法相当复杂，最后都是对着数据一个一个调的（）
# Solution

题意简单，不再赘述。

### Solution 1 (51 pts)

首先，发现将一个已经连成一段的同字母的一部分挪走，也就是把它切开，显然不优秀，换句话说可以把连续的相同字母缩成一个。

那么现在两串形如 `abababab`，`babab` 这样。

如果他们开头不同，那么每次交换第一个字母，就可以两边各缩短一位，需要的次数显然是两串中较长那个减去 $1$。

如果两串开头相同，花一次把其中一个的开头放到另一个即可，显然是长的扔短的更好。

~~我写完这里甚至天真地以为这就是正解。~~

### Solution 2 (76 pts)

好的观察一个大样例，自己思考一下，发现一个优化方案：

就是说当某一个串长度为 $1$ 之后，每次总长度就只会减少 $1$ 了，但是明明一次最多可以减少 $2$，亏了。

那么我们尝试第一次交换的时候就把两边尽量变得一样长。

对于两边开头不同的情况，我们尝试优化第一次交换，短串还是只拿 $1$ 个，长串拿一个大概是 $\frac{len_a-len_b}{2}$ 的奇数，这里需要具体打一下表搞个式子。

对于两边开头相同的情况，我们尝试优化上面“使两者开头不同”的过程，在这一次就平衡两侧长度。

于是很接近了，大部分数据通过，少部分还差了 $1$。

### Solution 2.1 (89 pts)

好的现在拿出没有通过的数据一眼丁真，发现了一些问题：

第一个是当两侧第一个不相等的时候，短串长度是不是 $1$ 是影响了具体长串换多长的，具体说：

$$l=\lfloor\frac{len_a-len_b}{2}\rfloor|1,len_b=1$$

$$l=\lfloor\frac{len_a-len_b+1}2\rfloor|1,len_b>1$$

其次是发现两个开头相等的时候，第一次只换掉一个有的时候也亏了，不能通过 `ababa` 和 `aba` 组合的情况。

### Solution 2.2 (100 pts)

原来我们可以通过第一个选取 $2$ 个第二个选取 $1$，把第一个缩短 $2$ 再做变得更优。

发现当 $len_a\ge 4,len_b \ge 2,(len_a-len_b) \text{ mod }4\neq1$ 的时候，这么做更优。

通过了。

（注：做法有简化）

## AC Code

```cpp
#include<bits/stdc++.h>
using namespace std;
string a,b;
int n,i;
typedef pair<char,int> pci;
vector<pci> pa,pb;
vector<pair<int,int> > an;
int rvt;
#define rev(x) reverse(x.begin(),x.end())
#define last(x) (x[x.size()-1])
int main()
{
	cin>>a>>b;
	char ls=a[0];
	int len=1;
	for(i=1;i<a.length();i++)
	{
		if(a[i]!=ls)
		{
			pa.push_back({ls,len});
			ls=a[i],len=1;
		 } 
		else len++;
	 }
	pa.push_back({ls,len});
	ls=b[0],len=1;
	for(i=1;i<b.length();i++)
	{
		if(b[i]!=ls)
		{
			pb.push_back({ls,len});
			ls=b[i],len=1;
		 } 
		else len++;
	 }
	pb.push_back({ls,len});
	if(pa.size()<pb.size()) rvt^=1,swap(pa,pb);
	rev(pa),rev(pb);
	if(pa[pa.size()-1].first==pb[pb.size()-1].first&&pa.size()>=4&&pb.size()>=2&&(pa.size()-pb.size())%4!=1)
	{
		pci a1=last(pa);pa.pop_back();pci a2=last(pa);pa.pop_back();pci b1=last(pb);pb.pop_back();
		an.push_back({a1.second+a2.second,b1.second});
		last(pa).second+=b1.second;
		last(pb).second+=a2.second;pb.push_back(a1);
	}
	if(pa.size()<pb.size())
	{
		for(auto &x:an) swap(x.first,x.second);
		rvt^=1,swap(pa,pb);
	}
	if(pa[pa.size()-1].first==pb[pb.size()-1].first)
	{
		int nd=((pa.size()-pb.size())/2)|1,tc=0;
		vector<pci> tr;
		for(i=1;i<=nd;i++) tr.push_back(last(pa)),tc+=last(pa).second,pa.pop_back();
		an.push_back({tc,0});
		last(pb).second+=last(tr).second,tr.pop_back();
		rev(tr);
		for(auto x:tr) pb.push_back(x);
	}
	
	else if(pa.size()-pb.size()>=4&&pb.size()==1||pb.size()>1&&pa.size()-pb.size()>=3)
	{
		int nd=0,tc=0;
		if(pb.size()==1) nd=((pa.size()-pb.size())/2)|1;
		else nd=((pa.size()-pb.size()+1)/2)|1;
		vector<pci> tr;
		int trb=0;
		for(i=1;i<=nd;i++) tr.push_back(last(pa)),tc+=last(pa).second,pa.pop_back();
		trb=last(pb).second,pb.pop_back();
		an.push_back({tc,trb});
		if(pb.size())
			last(pb).second+=last(tr).second,tr.pop_back();
		else
			pb.push_back({'a',last(tr).second}),tr.pop_back();
		last(pa).second+=trb;
		rev(tr);
		for(auto x:tr) pb.push_back(x);
	}
	rev(pa),rev(pb);
	while(pa.size()<pb.size()) pa.push_back({0,0});
	while(pa.size()>pb.size()) pb.push_back({0,0});
	rev(pa),rev(pb);
	while(pa.size()>1)
	{
		int al=pa[pa.size()-1].second,bl=pb[pb.size()-1].second;
		an.push_back({al,bl});
		pa.pop_back(),pb.pop_back();
		if(pa.empty()) pa.push_back({0,bl});
		else pa[pa.size()-1].second+=bl;
		if(pb.empty()) pb.push_back({0,bl});
		else pb[pb.size()-1].second+=al;
	}
	cout<<an.size()<<endl;
	for(auto &x:an)
	{
		if(rvt) swap(x.first,x.second);
		cout<<x.first<<" "<<x.second<<endl;
	}
	return 0;
 } 
```
# The End.
