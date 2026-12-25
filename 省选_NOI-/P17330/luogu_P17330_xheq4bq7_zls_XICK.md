## Preface

前置知识：

[【模板】Manacher](https://www.luogu.com.cn/problem/P3805)

[【模板】exKMP](https://www.luogu.com.cn/problem/P5410)

当然你也可以选择使用 PAM、SA、SAM、二分哈希之类的。

然后你需要知道这俩东西都是 $O(n)$ 以及为啥是 $O(n)$，本 Sol 会提出一些细节误区。

大佬们的题解写的都很精简，这里蒟蒻写一个适合阅读的。

## Sol & Details

题意是从 $s$ 中取出来 $x$，$t$ 中取出来 $y$（且为**前缀**），使得 $x+y$ 是回文串（且 $\left|x\right| > \left|y\right|$）。

这个长度的限制很性感，它意味着**回文中心一定在 $s$ 串里**：

于是 $x$ 就可以视为两部分：$y'+x_{res}$，这里 $y'$ 是 $y$ 的反转串，$x_{res}$ 是剩下的回文部分。

反转串怎么处理？注意 $y$ 是 $t$ 的前缀，所以我们使用 exKMP（Z 函数）：

这东西用来处理串与串的 LCP（最长公共前缀），欸那我们就可以想到**把 $s$ 反转**，直接在 $s$ 里匹配与 $t$ 的 LCP，就能得到每个位置可以匹配的 $t$ 的前缀长度了。

然后回文部分我们直接用 Manacher 或 PAM 跑出来每个位置的回文长度，记该位置为 $id$，回文的半长为 $half$（此时 $s$ 仍然是反转的）。

简单想一下答案怎么统计，在反转的 $s$ 中，某个位置 Z 函数值就是这里可以接上的 $y'$ 个数，在这个位置之前我们需要一个回文串（长度可以为 $0$）。

所以每个回文位置对 $\left[id,id+half\right]$ 都有 $1$ 的方案贡献，所以可以设置一个差分数组累计贡献，统计答案时前缀和就行。

最后的答案统计就是每个位置的 Z 函数值乘上差分数组（即可接的回文串数）加起来。

### Details

关于 exKMP，在模板题的第二部分（两串 Z 函数）可以从第二个串的位置开始，因为计算第一个答案（单串 Z 函数）已经把前面的处理了。

但是本题处理双串还是要从第一个串开始（这很显然，毕竟你并没有预先处理），否则当 $t$、$s$ 全为同一字符时，`z[i]=min(r-i+1,z[i-l+1]);` 这一句会跳到一个默认为 $0$ 的位置，Z 函数就要重新跑，时间退化到 $O(n^2)$。

关于 $id+half$ 的差分，Manacher 需要我们插入一些间隔符，所以注意映射回原下标的细节：

```cpp
int half=h[i]/2;
if(half){
	int id=(i+1)/2;//id 为回文中心（偶数长度则选右边）
	cnt[id]++;
	cnt[id+half]--;//由于间隔符 h[i] 实际多 1，分讨下奇偶发现这样处理是对的
}
```

然后没了。

::::success[AC Code]
```cpp
#include <bits/stdc++.h>
#define zls rp++
#define ll long long
#define ull unsigned long long
using namespace std;
const int inf=0x3f3f3f3f;
const ll md=998244353;
const double eps=1e-7;
int n,m,z[2000005],l,r,h[2000005];
ll ans=0,cnt[2000005];
string s,t,ss;
void work(){
	cin>>s>>t;
	n=s.size();m=t.size();
	//x(in s),y(in t) -> x=x1+x2 x2回文 x1=reverse(y)
	reverse(s.begin(),s.end());//反转后x1即为与t的 LCP 
	t=" "+t+"|"+s;
	l=r=0;z[1]=n+m+1;
	for(int i=2;i<=n+m+1;i++){//Z-Function
		if(i<=r)z[i]=min(r-i+1,z[i-l+1]);
		while(i+z[i]<=n+m+1&&t[z[i]+1]==t[i+z[i]])z[i]++;
		if(i+z[i]-1>r){
			l=i;
			r=i+z[i]-1;
		}
	}
	ss="&|";
	for(char c:s)ss+=c,ss+='|';
	ss+='$';
	l=r=0;
	for(int i=1;i<ss.size()-1;i++){//Manacher
		if(i<=r)h[i]=min(r-i+1,h[l-(i-l)]);
		while(ss[i-h[i]]==ss[i+h[i]])h[i]++;
		if(i+h[i]-1>r){
			l=i;
			r=i+h[i]-1;
		}
		int half=h[i]/2;
		if(half){
			int id=(i+1)/2;
			cnt[id]++;
			cnt[id+half]--; 
		}
	}
	for(int i=0;i<s.size();i++){
		if(i)cnt[i]+=cnt[i-1];
		ans+=cnt[i]*z[m+i+2];
	}
	cout<<ans;
}
int main(){
	//freopen("ansin.in","r",stdin);
	//freopen("ansout.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	work();
	return 0;
}
```
::::
