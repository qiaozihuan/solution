怎么这么像 NOIP2025 T4。

考虑分治，考虑一个序列折成两半，钦定左端点在左边，右端点在右办边，枚举左端点，考虑如果能找到最优右端点，然后给前缀贡献即可。

枚举右端点同理。

现在问题是怎么找到最优右端点。

考虑合法右端点是前缀，我们可以调整顺序，来每次前缀长度增加一。

考虑分数规划的想法，我们考虑 $f_i=a_i-x$，$x$ 是二分的答案，要求找到区间和大于等于 $0$。

假设固定 $x$，此时就是找到最大右端点。

考虑随着 $x$ 变化，某个可能右端点贡献是 $b-kx$。

考虑用斜率优化维护直线的办法维护这些直线得到凸包。

假设我们知道 $x$，就可以二分在哪个直线对应的区间，判断即可。

但是，我们首先 $x$ 是一个分数，二分很困难。

其次现在我们复杂度是三只 $\log$。

十分难办！

但是考虑怎么去掉一个 $\log$。

我们直接二分在哪个直线！

判断和这个直线融合的值是否会到更小的地方来判断二分。

我们一下子全解决了。

复杂度 $O(n\log^2 n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,k;
int a[1000009];
int as(int x){
	return (x<0?-x:x);
}
struct st{
	int a,b;//a/b
	bool operator<(const st dd)const{
		return (__int128)a*dd.b<(__int128)dd.a*b;
	}
	bool operator<=(const st dd)const{
		return (__int128)a*dd.b<=(__int128)dd.a*b;
	}
	bool operator>(const st dd)const{
		return (__int128)a*dd.b>(__int128)dd.a*b;
	}
	bool operator>=(const st dd)const{
		return (__int128)a*dd.b>=(__int128)dd.a*b;
	}
	bool operator==(const st dd)const{
		return (__int128)a*dd.b==(__int128)dd.a*b;
	}
	//a-bx
};
st xj(st x,st y){
	//t=(y.a-x.a)/(y.b-x.b)
	st ans;
	ans.a=y.a-x.a;
	ans.b=y.b-x.b;
	if(ans.b<0){
		ans.b*=-1;
		ans.a*=-1;
	}
	return ans;
}
st an[200009];
st stk[200009];
int b[200009];
st c[200009];
void fz(int l,int r){
	if(l==r){
		an[l]=max(an[l],{a[l],1ll});
		return;
	}
	int mid;
	mid=l+r;
	mid>>=1;
	fz(l,mid),fz(mid+1,r);int zz;int sm;int inn;
	b[mid]=0;
	for(int i=mid+1;i<=r;i++){
		b[i]=b[i-1]+a[i];
	}
	inn=0;
	stk[0]={0,0};
	sm=0;
	for(int i=l;i<=mid;i++){
		sm+=a[i];
	}
	c[l-1]={-1000000007,1};
	zz=mid;
	for(int i=l;i<=mid;sm-=a[i],i++){
		c[i]={-1000000007,1};
		while(zz<r&&zz+1<=i+k-1){
			++zz;
			st w;
			w={b[zz],zz-mid};
			while(inn&&xj(w,stk[inn])>=xj(stk[inn],stk[inn-1])){
				--inn;
			}
			stk[++inn]=w;
		}
		if(i+k-1<mid){
			continue;
		}
		int el,er;
		el=0,er=inn;
		while(el<er){
			int miid;
			miid=el+er;
			miid>>=1;
			st w;
			w={sm+stk[miid].a,mid-i+1+stk[miid].b};
			if(w<xj(stk[miid],stk[miid+1])){
				el=miid+1;
			}else{
				er=miid;
			}
		}
		c[i]={sm+stk[el].a,mid-i+1+stk[el].b};
	}
	for(int i=l;i<=mid;i++){
		c[i]=max(c[i],c[i-1]);
		an[i]=max(an[i],c[i]);
	}
	b[mid+1]=0;
	for(int i=mid;i>=l;i--){
		b[i]=b[i+1]+a[i];
	}
	inn=0;
	stk[0]={0,0};
	sm=0;
	for(int i=mid+1;i<=r;i++){
		sm+=a[i];
	}
	zz=mid+1;
	for(int i=r;i>=mid+1;sm-=a[i],i--){
		c[i]={-1000000007,1};
		while(zz>l&&zz-1>=i-k+1){
			--zz;
			st w;
			w={b[zz],mid-zz+1};
			while(inn&&xj(w,stk[inn])>=xj(stk[inn],stk[inn-1])){
				--inn;
			}
			stk[++inn]=w;
		}
		if(mid+1<i-k+1){
			continue;
		}
		int el,er;
		el=0,er=inn;
		while(el<er){
			int miid;
			miid=el+er;
			miid>>=1;
			st w;
			w={sm+stk[miid].a,i-mid+stk[miid].b};
			if(w<xj(stk[miid],stk[miid+1])){
				el=miid+1;
			}else{
				er=miid;
			}
		}
		
		c[i]={sm+stk[el].a,i-mid+stk[el].b};
	}
	c[r+1]={-1000000007,1};
	for(int i=r;i>=mid+1;i--){
		c[i]=max(c[i],c[i+1]);
		an[i]=max(an[i],c[i]);
	}
}
signed main(){
	std::ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>k;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		an[i]={-1000000007,1};
	}
	fz(1,n);
	for(int i=1;i<=n;i++){
		int g;
		g=__gcd(as(an[i].a),an[i].b);
		an[i].a/=g,an[i].b/=g;
		cout<<an[i].a<<"/"<<an[i].b<<endl;
	}
	return 0;
} 
```
