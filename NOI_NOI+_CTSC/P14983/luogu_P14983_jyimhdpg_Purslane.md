很神奇，但是也不难想到。下面用 $(p,q,r)$ 表示三种概率。

考虑如何判定牛 $(p_1,q_1,r_1)$ 能不能打败 $(p_2,q_2,r_2)$。发现等价于：$p_1q_2 + q_1r_2 + r_1 p_2 - p_1r_2 - q_1p_2 - r_1q_2 > 0$。

敏锐一点的同学发现：这个结果就相当于 $((p_1,q_1,r_1) \times (p_2,q_2,r_2))\cdot (1,1,1) > 0$。

向量叉乘具有线性性，因此只需要保留垂直于 $(1,1,1)$ 的分量。这里向量可以伸缩，一个合理的变换是 $(p,q,r) \to (2p-q-r,2q-p-r,2r-p-q)$（先变成 $(3p,3q,3r)$，此时平行于 $(1,1,1)$ 的分量为 $(p+q+r,p+q+r,p+q+r)$，直接减掉）。

这样叉乘就变成二维的了。我们进行极角排序（注意，如果变换后 $(p,q)=0$ 那么这个向量没用，不考虑。因此，直接对 $xy$ 平面的投影极角排序是对的）。

考虑什么时候不合法，有两种情况：

1. 某个方向的向量（如果向量共线但是相反，我们认为方向不同）选了 $\ge 2$ 个；
2. 三个向量可以被包含在一个半平面之内。

这是极角排序模板题。

复杂度 $O(n \log n)$。我的代码可能爆 `long long`（计算叉积那里），但是过了，懒得管。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;

const int MAXN=4e5+10;

int T,n;
struct Vec {int x,y,z;};
int operator *(Vec A,Vec B) {return A.x*B.y+A.y*B.z+A.z*B.x-A.x*B.z-A.y*B.x-A.z*B.y;}
int calc_squad(Vec v) {
	if(v.x>=0&&v.y>=0) return 1;
	if(v.y>=0) return 2;
	if(v.x<0) return 3;
	return 4;	
}
bool operator <(Vec A,Vec B) {
	int i=calc_squad(A),j=calc_squad(B);
	if(i!=j) return i<j;
	return A*B>0;
}
bool operator ==(Vec A,Vec B) {return (A.x==B.x)&&(A.y==B.y)&&(A.z==B.z);}
vector<Vec> vec;

Vec a[MAXN];
int pre[MAXN],L[MAXN],R[MAXN],pre2[MAXN];

signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>T;
	while(T--) {
		cin>>n,vec.clear();
		ffor(i,1,n) {
			int x,y,z;cin>>x>>y>>z;
			if(x!=y||y!=z) {
				int div=abs(__gcd(__gcd(2*x-y-z,2*y-x-z),2*z-x-y));
				vec.push_back({(2*x-y-z)/div,(2*y-x-z)/div,(2*z-x-y)/div});
			}
		}
		sort(vec.begin(),vec.end());
		n=vec.size();int ans=n*(n-1)*(n-2)/6,pos=1;
		if(n==0) {cout<<0<<'\n';continue ;}
		ffor(i,1,n) a[i]=vec[i-1];
		n=unique(a+1,a+n+1)-a-1;
		ffor(i,1,n) a[i+n]=a[i];
		
		ffor(i,1,n+n) pre[i]=0;
		for(auto pr:vec) {
			if(!(a[pos]==pr)) pos++;
			pre[pos]++,pre[pos+n]++;	
		}
		ffor(i,1,n) pre2[i]=pre2[i+n]=pre[i]*pre[i];
		ffor(i,2,n+n) pre[i]+=pre[i-1],pre2[i]+=pre2[i-1];
				
		R[n+n]=n+n;
		roff(i,n+n-1,1) {
			R[i]=R[i+1];
			if(R[i]==i+n) R[i]--;
			while(a[i]*a[R[i]]<0) R[i]--;
		}
		ffor(i,1,n) {
			int c1=pre[i]-pre[i-1];
			ans-=c1*(c1-1)/2*(pre[n]-c1)+c1*(c1-1)*(c1-2)/6;
			int c2=pre[R[i]]-pre[i];
			if(R[i]!=i) ans-=c1*(-(pre2[R[i]]-pre2[i])+(pre[R[i]]-pre[i])*(pre[R[i]]-pre[i]))/2;
		}
		cout<<ans<<'\n';
	}
	return 0;
}
```
