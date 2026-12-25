$7734$，Exact Hell，rngdle EP 大增。

一道细节较多的构造题，下面来分享一种不太一样的做法。

以下设 $n=|S|$。

首先这个 $10000$ 的限制很宽松，因此我们大概可以随便构造。当 $n$ 较小时会出现无解的情况，我们直接随机操作，若 $>10000$ 次则直接报告无解。然后我们发现 $n$ 大于某个值均有解，于是考虑归纳构造 $n$ 较大的情况。

考虑一些基本操作，比如怎样交换两个长度为 $2$ 的段。类比交换两个数的过程，设这两个段的左端点分别为 $a,b$，左空格为 $c$，我们依次实行：

$$(a,c)\\(b,a)\\(c,b)$$

就可以交换 $a,b$ 段了。

那么我们考虑不断将前面的 $2$ 个连续的 $1$ 与左空格前面的两个数交换，再将左空格前面的两个数与空格交换，就可以将 $n$ 的情况转化为 $n-2$ 的情况。有一个小问题是左空格前面的两个数可能与两个 $1$ 的位置有交，由于我们 $n$ 足够大，我们直接将这两个 $1$ 与位置 $1,2$ 交换，再执行上述过程即可。

如果前面没有两个连续的 $1$ 了，第一种情况是没有 $1$ 了，那么我们直接输出方案。第二种情况是有且只有一个 $1$。设其位置为 $x$。若 $x>1$，我们直接将 $x-1,x$ 用两个连续的 $1$ 的方法操作并输出方案。否则由于 $n$ 足够大，我们仍能找到两个合法位置 $y,y+1$，将 $x,x+1$ 和 $y,y+1$ 交换后再执行上述过程。

最后一种情况是有多于一个 $1$。考虑两个不同位置的 $1$，靠左的下标为 $l$，靠右的下标为 $r$。由于它们不相邻，因此 $l+1\not=r$。由于 $n$ 足够大，我们考虑找到连续四个不为空格的位置 $i,i+1,i+2,i+3$ 使其不与 $l,l+1$ 或 $r-1,r$ 相交。我们先将 $l,l+1$ 换到 $i+2,i+3$ 位置，再将 $r-1,r$ 换到 $i,i+1$ 位置，那么 $i+1,i+2$ 位置均为 $1$，移到末尾即可。

发现上述做法可以处理 $n>15$ 的情况，$n\le15$ 直接用小数据的做法随机即可。

::::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,l,r,i,j;
string s;
vector<pair<int,int> >v;
void SWAP(int x,int y){
	v.emplace_back(x,n-1);
	v.emplace_back(y,x);
	v.emplace_back(n-1,y);
	swap(s[x],s[y]);
	swap(s[x+1],s[y+1]);
}
void MOVE(int x){
	if(x>n-5){
		SWAP(x,1);
		x=1;
	}
	v.emplace_back(x,n-1);
	v.emplace_back(n-3,x);
	s[x]=s[n-3];
	s[x+1]=s[n-2];
	s[n-3]=s[n-2]='.';
	n-=2;
}
void PRINT(){
	cout<<v.size();
	for(auto i:v)cout<<'\n'<<i.first<<' '<<i.second;
	exit(0);
}
int main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>s;
	n=s.size();
	s="#"+s;
	while(n>15){
		for(i=1;i<n;i++){
			if(s[i]=='1'&&s[i+1]=='1'){
				MOVE(i);
				break;
			}
		}
		if(i<n)continue;
		l=r=0;
		for(i=1;i<n;i++){
			if(s[i]=='1'){
				if(!l)l=i;
				r=i;
			}
		}
		if(!l)PRINT();
		if(l==r){
			if(l>1)MOVE(l-1);
			else{
				SWAP(l,l+2);
				MOVE(l+1);
			}
			PRINT();
		}
		for(i=1;i<n-4;i++){
			if((l+1<i||l>i+3)&&(r<i||r>i+4)){
				SWAP(l,i+2);
				SWAP(r-1,i);
				MOVE(i+1);
				break;
			}
		}
	}
	mt19937 rnd(time(0));
	while(1){
		if(v.size()>10000)return cout<<-1,0;
		for(i=1;i<=n;i++)for(j=i+1;j<=n;j++)if(s[i]=='1'&&s[j]=='0')goto g;
		return PRINT(),0;
		g:i=rnd()%(n-1)+1;
		if(s[i]!='.'&&s[i+1]!='.'){
			for(j=1;s[j]!='.';j++);
			v.emplace_back(i,j);
			swap(s[i],s[j]);
			swap(s[i+1],s[j+1]);
		}
	}
}
```
::::
