显然操作 $1$ 回答就是集合 $[l,r]$ 和其补集的 min 的 max。

考虑三分，将原序列分成三段，然后我们询问三个区间，显然一定有两个答案相等且剩下一个更大，实际上我们只需要知道两个区间即可得知第三个区间的询问结果，而询问更大的区间不可能包含 $0$，我们可以扔掉。

但是我们不能直接三分，因为扔掉一个区间后剩下的两个区间可能不相连，我们可以将较大的区间分半（和剩下的哪个区间形成三部分），因为这样 $2$ 次即可整个区间减半，然后我们可以用 map 维护 $[l,r]$ 答案，每次只需要问一次，因此操作 $1$ 的次数是 $2\log n$ 的。

最后还有 $2$ 个位置没有确定，直接用 $2$ 操作判一下即可。

记得特判 $n=1$ 的情况。

```cpp
#include<bits/stdc++.h>
#define int long long
#define double long double
using namespace std;
inline int read(){
	char c=getchar();
	int f=1,ans=0;
	while(c<48||c>57) f=(c==45?f=-1:1),c=getchar();
	while(c>=48&&c<=57) ans=(ans<<1)+(ans<<3)+(c^48),c=getchar();
	return ans*f;
}
#define pii pair<int,int>
map<pii,int>mp;
inline int get(int l,int r){if (mp.count({l,r})) return mp[{l,r}];printf("? 1 %lld %lld\n",l,r);fflush(stdout);return mp[{l,r}]=read();} 
main(){
	int n=read();
	if (n==1){puts("! 1");fflush(stdout);return 0;}
	int l1=1,r1=n/2,l2=n/2+1,r2=n;
	while(l1!=r1||l2!=r2){
		if (r1-l1+1>=r2-l2+1){
			int mid=l1+r1>>1;
			int x=get(l1,mid),y=get(l2,r2);
			if (x==y) r1=mid;
			else if (x>y) l1=mid+1,mp[{l1,r1}]=y;
			else r2=r1,r1=mid,l2=mid+1,mp[{l2,r2}]=mp[{l1,r1}];
		}
		else{
			int mid=l2+r2>>1;
			int x=get(l2,mid),y=get(l1,r1);
			if (x==y) r2=mid;
			else if (x>y) l2=mid+1,mp[{l2,r2}]=y;
			else l1=l2,l2=mid+1,r1=mid,mp[{l2,r2}]=mp[{l1,r1}];
		}
	} 
	printf("? 2 %lld %lld\n",l1,l1);fflush(stdout);
	int x=read();
	printf("! %lld\n",x==-1?l1:l2);fflush(stdout);
    return 0;
}
```
