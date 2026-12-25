# 前话：

感觉其中几篇题解有点随机说话的韵味……想了一个晚饭时间呢。

来一篇有图解的吧。

这篇题解的内容相对重复……但是有图解也算是它的优势吧。

# 题意：

给你一个大字符串 $S$ 和一些小字符串 $s$。

你要把所有的小字符串 $s$ 分成两组，这两组字符串按照长度排列后，每一个字符串都是它后继的子串，每组字符串的最后一个字符串都必须是大字符串 $S$ 的子串。

# 思路：

## 你需要事先知道的：

首先说一些前置的内容。（你需要了解这些内容，否则很难理解构造原理，这一段比较啰嗦，如果不想看可以直接往后看）

首先我们可以发现，如果一个字符串 $A$ 是 $B$ 的子串，而 $B$ 是 $C$ 的子串，那么 $A$ 一定是 $C$ 的子串。这是显然的，我认为不需要证明。（如果你看不懂建议重修字符串）

然后，我们发现，如果字符串 $A$ 比字符串 $B$ 更长，那么 $A$ 不可能是 $B$ 的子串，我认为这也是显而易见的。

## 正文：

我们创建两个栈，表示这两组字符串到目前为止的情况，很容易发现，它们内部字符串的长度从栈顶到栈底是严格单调递减的。

我们发现，遗传路径从前往后长度肯定是越来越长的。所以我们可以从最长的小字符串开始处理。

对于每一个小字符串：

- 如果这两个栈都是空的，那我们直接随便放即可。

- 如果这两个栈的其中一个是空的，那我们先看那个有东西的栈，如果这个小字符串是栈顶元素的子串，那么我们直接把小字符串放在这个栈里面（如果无法理解为什么不考虑放到空栈里面，看图），否则别无他法，只能放到空栈里面。

![](https://cdn.luogu.com.cn/upload/image_hosting/ntv4zoah.png)

- 如果这两个栈的栈顶都不是空的，那么我们来分讨：

- 如果这个小字符串不是这两个栈中任意一个栈的栈顶元素的子串，那么毫无疑问，完蛋了，输出 impossible 吧。

- 如果这个小字符串只是其中一个栈的栈顶元素的子串，那么我们把他放入那个栈吧。

- 如果这个小字符串既能放到左边也能放到右边呢？

这就是这道题的难点了。

对于这些犹豫不决的字符串，我们肯定不可能直接把它随便放到其中一个栈，但又不能跳过它放任不管，于是我们新建一个栈，这个栈名为“缓存栈”。缓存栈存放的是那些我们目前犹豫不决的字符串。

我们重新看回这个字符串，如果它能进入缓存栈，那么我们就把他塞进去，理由同上面是否应该把元素塞进空栈：会平白无故多一些约束条件！

但如果不行呢？

如果这个字符串无法进入缓存栈，但我们又知道两边都是可以放入两个栈的，那我们给两边各画一条出路，让两边分别塞进一个栈，清空缓存栈。

![](https://cdn.luogu.com.cn/upload/image_hosting/xp4fa2c1.png)

但这时候，有人就要说了：唉，如果此时又来了一个元素，它只能放入一个或者零个栈里面，它可能破坏原本缓存栈内部元素两边都能放的特性，那你该怎么办捏？

对于能放入零个栈的元素，无论缓存栈怎么放，都还是无解，直接 impossible 吧。

对于能放入一个栈的，首先，由我们前面达成的共识，“如果 $A$ 是 $B$ 的子串，$B$ 是 $C$ 的子串，那么 $A$ 是 $C$ 的子串”可以得出，这个元素是一定和缓存栈不兼容的，因为如果它能塞进缓存栈，而由于缓存栈里的元素是两个栈顶的子串，所以这个元素又成了两个栈顶都能放的元素？违反设定。

那么我们就把他放入他自己能放的那个栈吧，缓存栈里的元素全都塞进另一个栈里面，清空缓存栈。

那么对于所有小字符串我们就都能处理了，那这道题也就这样结束吧。

当然，还有你们~~最讨厌~~最喜欢的环节：

:::success[AC code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=4e3+10;
int n;
string s,a[N];
int p1[N],p2[N],buf[N];
int sz1=0,sz2=0,szb=0;
bool sub(const string& x,const string& y){
	int i=0,j=0;
	while(i<x.size()&&j<y.size()){
		if(x[i]==y[j])i++;
		j++;
	}
	return i==x.size();
}
bool check(int id,int top){
	if(top==-1)return true;
	return sub(a[id],a[top]);
}
bool cmp(int x,int y){
	return a[x].size()>a[y].size();
}
int id[N];
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>s;
	for(int i=0;i<n;++i)cin>>a[i];
	for(int i=0;i<n;++i){
		if(!sub(a[i],s)){
			cout<<"impossible\n";
			return 0;
		}
	}
	for(int i=0;i<n;i++)id[i]=i;
	sort(id,id+n,cmp);
	for(int i=0;i<n;){
		int j=i;
		while(j<n&&a[id[j]].size()==a[id[i]].size())j++;
		if(j-i>2){
			cout<<"impossible\n";
			return 0;
		}
		i=j;
	}
	for(int i=0;i<n;++i){
		int x=id[i],t1,t2;
		if(sz1==0)t1=-1;
		else t1=p1[sz1-1];
		if(sz2==0)t2=-1;
		else t2=p2[sz2-1];
		bool c1=check(x,t1),c2=check(x,t2);
		if(!c1&&!c2){
			cout<<"impossible\n";
			return 0;
		}
		if(c1&&!c2){
			for(int i=0;i<szb;i++)p2[sz2++]=buf[i];
			szb=0;
			p1[sz1++]=x;
		}else if(!c1&&c2){
			for(int i=0;i<szb;i++)p1[sz1++]=buf[i];
			szb=0;
			p2[sz2++]=x;
		}else{
			bool ok;
			if((szb==0)||check(x,buf[szb-1]))ok=true;
			else ok=false;
			if(ok)buf[szb++]=x;
			else{
				for(int i=0;i<szb;i++)p1[sz1++]=buf[i];
				szb=0;
				p2[sz2++]=x;
			}
		}
	}
	for(int i=0;i<szb;i++)p1[sz1++]=buf[i];
	reverse(p1,p1+sz1);
	reverse(p2,p2+sz2);
	cout<<sz1<<' '<<sz2<<'\n';
	for(int i=0;i<sz1;i++)cout<<a[p1[i]]<<'\n';
	for(int i=0;i<sz2;i++)cout<<a[p2[i]]<<'\n';
	return 0;
}
```
:::

但我认为，如果只是将题解主人的代码复制，而不好好理解这道题的内涵的话，是对自己极其不尊重的行为，为了你自己，请不要抄题解。
