首先看到这个题，因为它要求需要有一个长度大于等于三的等差数列，所以我们只需要找一个长度为三的等差数列即可。

对于找三元的等差数列，常见的方法是枚举中间项。枚举每一个 $a_{i}$ 向左和向右寻找 $a_{i}+d$ 与 $a_{i}-d$，我们知道：如果存在等差数列，则 $a_{i}+d$ 与 $a_{i}-d$，必定有一个在 $a_{i}$ 前出现，有一个在 $a_{i}$ 后出现。所以我们在枚举 $a_{i}$ 时，用一个桶记录，我们记为 $vis$，将到 $a_{i}$ 时出现过的数标记为 $1$，未出现的为 $0$ ，若有关于 $a_{i}$ 为中项的等差数列存在：则 $vis_{a_{i}+d}$ 与 $vis_{a_{i}-d}$ 必定为一个 $0$ 与一个 $1$。所以我们在枚举 $a_{i}$ 时，我们只需要寻找是否有一组 $a_{i}+d$ 与 $a_{i}-d$ 的 $vis$ 值不一样即可，通过枚举 $d$ 我们可以得到答案。这样的做法时间复杂度为 $O(N^{2})$，无法通过此题。

因此我们考虑优化。因为我们无法对枚举 $a_{i}$ 优化，所以我们考虑优化枚举 $d$ 的过程。我们发现，如果不存在以 $a_{i}$ 为中项的等差数列，则所有可能的 $d$ 的都需要满足 $vis_{a_{i}+d}=vis_{a_{i}-d}$，则我们要求这是一个在 $vis$ 上关于 $a_{i}$ 的回文串，所以我们只需要判断回文串即可。而对于判断回文串，我们可以考虑 hash。对于左边的串我们从左到右算 hash，而右边的串我们从右到左算 hash。若这两个不等，则说明一定存在一个等差数列。而如果我们需要动态维护并动态查询，所以自然想到线段树。需要维护两种 hash 值。时间复杂度 $O(N\log{N})$。

一些代码细节写在代码注释里。

```cpp
#include<bits/stdc++.h>
#define lc (p<<1)
#define rc (p<<1|1)
#define int long long
using namespace std;
int read(){
	int f=1,k=0;char c=getchar();
	while((c<'0'||c>'9')&&c!='-') c=getchar();
	if(c=='-') c=getchar();
	while(c>='0'&&c<='9') k=(k<<3)+(k<<1)+c-48,c=getchar();
	return f*k;
} 
const int mod=1e9+7;
const int N=5e5+10;
const int base=31;
int T,n,a[N],bas[N]={1};
struct tree{
	int len,zhsh,fhsh;//zhsh代表从左往右的hash值，fhsh代表从右往左的hash值
}t[N<<2];
void pushup(int p){
	t[p].len=t[lc].len+t[rc].len;
	t[p].zhsh=(t[lc].zhsh*bas[t[rc].len]%mod+t[rc].zhsh)%mod;
	t[p].fhsh=(t[rc].fhsh*bas[t[lc].len]%mod+t[lc].fhsh)%mod;
}
void build(int p,int l,int r){
	if(l==r){t[p].len=1,t[p].zhsh=t[p].fhsh=0;return;}
	int mid=(l+r)>>1;
	build(lc,l,mid);build(rc,mid+1,r); 
	pushup(p);
}
void update(int p,int l,int r,int pos){
	if(l==pos&&pos==r){t[p].zhsh=t[p].fhsh=1;return;}
	int mid=(l+r)>>1;
	if(mid>=pos) update(lc,l,mid,pos);
	else update(rc,mid+1,r,pos);
	pushup(p);
}
int query1(int p,int l,int r,int ql,int qr){
	if(ql<=l&&r<=qr) return t[p].zhsh;
	int mid=(l+r)>>1,ans1,ans2,flag1=0,flag2=0;
	if(mid>=ql) ans1=query1(lc,l,mid,ql,qr),flag1=1;
	if(mid<qr) ans2=query1(rc,mid+1,r,ql,qr),flag2=1;
	if(flag1&&flag2) return (ans1*bas[min(qr,r)-mid]%mod+ans2)%mod;//注意区间长度的右端点是qr与r的较小值
	if(flag1) return ans1;
	return ans2;
}
int query2(int p,int l,int r,int ql,int qr){
	if(ql<=l&&r<=qr) return t[p].fhsh;
	int mid=(l+r)>>1,ans1,ans2,flag1=0,flag2=0;
	if(mid>=ql) ans1=query2(lc,l,mid,ql,qr),flag1=1;
	if(mid<qr) ans2=query2(rc,mid+1,r,ql,qr),flag2=1;
	if(flag1&&flag2) return (ans2*bas[mid-max(ql,l)+1]%mod+ans1)%mod;
	if(flag1) return ans1;
	return ans2;
}
signed main(){
	T=read();
	for(int i=1;i<=5e5;i++) bas[i]=bas[i-1]*base%mod;//预处理hash值左右移动需要用的数组
	while(T--){
		n=read();int flag=0;
		for(int i=1;i<=n;i++) a[i]=read();
		build(1,1,n);
		for(int i=2;i<n;i++){
			update(1,1,n,a[i-1]);
			if(a[i]==1||a[i]==n) continue;
			int le=min(a[i]-1,n-a[i]);//最多只能扩展该点对两边距离的较小值
			if(query1(1,1,n,a[i]-le,a[i]-1)!=query2(1,1,n,a[i]+1,a[i]+le)){
				puts("Y"),flag=1;
				break;
			}
		}
		if(!flag) puts("N");
	}
	return 0;
}
```
