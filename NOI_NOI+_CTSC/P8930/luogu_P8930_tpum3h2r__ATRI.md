很板的一道题。

---

### 题意

给定一个长度为 $n$ 的序列 $a$，并进行 $m$ 次操作。  

操作一：单点修改。将 $a_{p}$ 增加 $x$。  

操作二：询问。将下标属于 $[l,r]$，取值属于 $[p,q]$ 的数取出，并对它们进行若干次**抵消操作**。具体是指，可以不限次数的使两个相同的数一起消失。但是如果某一次抵消使某一个值完全消失了，那么对于所有比他小的值出现次数都会减少一，并立刻停止不再继续进行抵消。比如我只有两个 $3$，还有三个 $2$。我将两个 $3$ 进行抵消操作，此时我令 $3$ 消失了，那么 $2$ 的出现次数将会从三次变成两次，并且本次操作停止。我们要回答的是，结束这次操作后，剩下的数中最小值的最大值是多少。   

### 题意转换


这个询问操作看着好讨厌，那么我们把它化简一下。  

显然，对于出现奇数次的数，我们无法只对它抵消到消失。那么我们需要一直把它抵消到只剩一个数，如果在比它大的数消失后自己跟着清零肯定是最好的。可见抵消使一个数消失后，比它小的所有出现次数为奇数的数也会跟着消失。所以我们只需要考虑出现偶数次的数。  
而对于出现偶数次的数，我们发现如果要让这个数消失，只能对这个数一直做抵消。否则使更大的出现次数为偶数的数消失，这个数至少也还剩一个。所以使其他的出现次数为偶数的数抵消到消失，最后的结果一定会是最小的出现次数为偶数的数。只有抵消最小的出现次数为偶数的数到消失，结果才会更优，是最小的出现次数为偶数的数的后继。   

如果不存在出现次数为偶数的数显然输出 $-1$。

于是我们目标明确了，询问的是这段区间内在给定值域内的最小的出现次数为偶数的数的后继。   

---

### 实现

时限两秒且 $1\le n,m\le10^5$，考虑使用带修莫队，甚至可以直接把[板子](https://www.luogu.com.cn/problem/P1903)复制过来。但是我们直接使用带修莫队的话询问的复杂度就太大了。所以往里面塞一个值域分块就好了。而且题目还保证了在任意时刻都有 $\forall i,a_i\in[1,n]$，改啥数直接往里桶里塞就行了。询问的时候就用值域分块。~~哦对了，不要忘记初始化每一块内的左右端点。~~

---

### 代码

::::success[code]
```cpp
/*
——我们的时间，就这样开始了。
海风吹拂着面颊……纯白色的羽毛从天空中降下。

我们手牵着手仰望着天空，立下要去恋爱的誓言————
*/
#include<bits/stdc++.h>
//#pragma GCC optimize(1,2,3,"Ofast","inline")
#define min(a,b) (a<b?a:b)
#define max(a,b) (a>b?a:b)
#define int long long
using namespace std;
inline int read(){
	int x=0;char ch=getchar();
	int f=1;
	for(;ch>'9'||ch<'0';ch=getchar())if(ch=='-')f=-1;
	for(;ch>='0'&&ch<='9';){
		x=(x<<1)+(x<<3)+(ch^48);
		ch=getchar();
	}
	return x*f;
}

struct node1{
	int l,r,ans,t;
	int ll,rr;
	int id;
}b[140000];
int lenb;

struct node2{
	int p,x;
}ch[140000];
int lenc;

int n,q,h,t,a[140000],st[100000],belong[140000];

int hh,tt,sum[1010],bl[100010];
int e[1010];
int L[1010],R[1010];

int l=1,r=0,k=0;

inline bool cmp1(node1 a,node1 b){
	if(belong[a.l]!=belong[b.l])return belong[a.l]<belong[b.l];
	if(belong[a.r]!=belong[b.r])return belong[a.r]<belong[b.r];
	return a.t<b.t;
}
inline bool cmp2(node1 a,node1 b){return a.id<b.id;}

inline void upr(){
	r++;
	st[a[r]]++;
	if(st[a[r]]%2==0)sum[bl[a[r]]]++;
	else if(st[a[r]]!=1)sum[bl[a[r]]]--;
	if(st[a[r]]==1)e[bl[a[r]]]++;
	
}
inline void downl(){
	l--;
	st[a[l]]++;
	if(st[a[l]]%2==0)sum[bl[a[l]]]++;
	else if(st[a[l]]!=1)sum[bl[a[l]]]--;
	if(st[a[l]]==1)e[bl[a[l]]]++;
}
inline void upl(){
	st[a[l]]--;
	if(st[a[l]]%2==1)sum[bl[a[l]]]--;
	else if(st[a[l]]!=0)sum[bl[a[l]]]++;
	if(st[a[l]]==0)e[bl[a[l]]]--;
	l++;
}
inline void downr(){
	st[a[r]]--;
	if(st[a[r]]%2==1)sum[bl[a[r]]]--;
	else if(st[a[r]]!=0)sum[bl[a[r]]]++;
	if(st[a[r]]==0)e[bl[a[r]]]--;
	r--;
}
inline void upk(){
	k++;
	if(ch[k].p>r||ch[k].p<l){
		a[ch[k].p]+=ch[k].x;
		return ;
	}
	st[a[ch[k].p]]--;
	if(st[a[ch[k].p]]%2==1)sum[bl[a[ch[k].p]]]--;
	else if(st[a[ch[k].p]]!=0)sum[bl[a[ch[k].p]]]++;
	if(st[a[ch[k].p]]==0)e[bl[a[ch[k].p]]]--;
	a[ch[k].p]+=ch[k].x;
	st[a[ch[k].p]]++;
	if(st[a[ch[k].p]]%2==0)sum[bl[a[ch[k].p]]]++;
	else if(st[a[ch[k].p]]!=1)sum[bl[a[ch[k].p]]]--;
	if(st[a[ch[k].p]]==1)e[bl[a[ch[k].p]]]++;
}
inline void downk(){
	if(ch[k].p>r||ch[k].p<l){
		a[ch[k].p]-=ch[k].x;
		k--;
		return ;
	}
	st[a[ch[k].p]]--;
	if(st[a[ch[k].p]]%2==1)sum[bl[a[ch[k].p]]]--;
	else if(st[a[ch[k].p]]!=0)sum[bl[a[ch[k].p]]]++;
	if(st[a[ch[k].p]]==0)e[bl[a[ch[k].p]]]--;
	a[ch[k].p]-=ch[k].x;
	st[a[ch[k].p]]++;
	if(st[a[ch[k].p]]%2==0)sum[bl[a[ch[k].p]]]++;
	else if(st[a[ch[k].p]]!=1)sum[bl[a[ch[k].p]]]--;
	if(st[a[ch[k].p]]==1)e[bl[a[ch[k].p]]]++;
	k--;
}

inline int query(int l1,int r1){
	int flag=0;
	if(bl[l1]==bl[r1]){
		for(int i=l1;i<=r1;i++){
			if(flag&&st[i])return i;
			if(st[i]%2==0&&st[i]!=0)flag=1;
		}
		return -1;
	}
	else {
		for(int i=l1;i<=R[bl[l1]];i++){
			if(flag&&st[i])return i;
			if(st[i]%2==0&&st[i]!=0)flag=1;
		}
		for(int i=bl[l1]+1;i<=bl[r1]-1;i++){
			if(sum[i]!=0||(flag&&e[i])){
				for(int j=L[i];j<=R[i];j++){
					if(flag&&st[j])return j;
					if(st[j]%2==0&&st[j]!=0)flag=1;
				}
			}
		}
		for(int i=L[bl[r1]];i<=r1;i++){
			if(flag&&st[i])return i;
			if(st[i]%2==0&&st[i]!=0)flag=1;
		}
		return -1;
	}
}

inline void handle(){
	for(int i=1;i<=lenb;i++){
		while(r<b[i].r)upr();
		while(l>b[i].l)downl();
		while(r>b[i].r)downr();
		while(l<b[i].l)upl();
		while(k<b[i].t)upk();
		while(k>b[i].t)downk();
		b[i].ans=query(b[i].ll,b[i].rr);
	}
	return ;
}
signed main(){
	n=read(),q=read();
	for(int i=1;i<=n;i++)a[i]=read();
	while(h*h*h<n*n)h++;
	t=n/h;
	if(n%h)t++;
	hh=sqrt(n*1.1),tt=n/hh;
	if(n%hh)tt++;
	for(int i=1;i<=tt;i++){
	    L[i]=(i-1)*hh+1;
	    R[i]=min(i*hh,n);
	}
	for(int i=1;i<=n;i++)belong[i]=(i-1)/h+1;
	for(int i=1;i<=n;i++)bl[i]=(i-1)/hh+1;
	for(int i=1;i<=q;i++){
		int id=read();
		if(id==2){
			b[++lenb].l=read(),b[lenb].r=read();
			b[lenb].ll=read(),b[lenb].rr=read();
			b[lenb].t=lenc,b[lenb].ans=0;b[lenb].id=lenb;
		}
		else {
			ch[++lenc].p=read(),ch[lenc].x=read();
		}
	}
	sort(b+1,b+lenb+1,cmp1);
	handle();
	sort(b+1,b+lenb+1,cmp2);
	for(int i=1;i<=lenb;i++)cout<<b[i].ans<<'\n';
	return 0;
}
```
