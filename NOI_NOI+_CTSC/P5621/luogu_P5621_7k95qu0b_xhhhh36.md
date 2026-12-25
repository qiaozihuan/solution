[传送门](https://www.luogu.com.cn/problem/P5621)

本题为四维偏序，使用 cdq 套 cdq 套 cdq 优化 dp 来解决，不使用任何数据结构，复杂度 $O(n\log^4 n)$。不过要通过本题需要开 c++20 吸氧和使用一些优化。

设 $dp_i$ 为必须击杀第 $i$ 只崩坏兽获得的最大可爱值，设 $a_i,b_i,c_i,d_i,w_i$，分别为第 $i$ 只崩坏兽的生命力，能量力，攻击力，防御力和崩坏能。那么答案为 $\max_{i=1}^{n} dp_i$，$dp_i$ 的初值为 $w_i$。$dp_i=\max_{j=1}^{n}dp_j+w_i(a_j\le a_i,b_j\le b_i,c_j\le c_i,d_j\le d_i,i\ne j)$ 直接转移是 $O(n^2)$ 的，考虑优化。

使用 cdq 分治优化 dp。因为在更新时要保证所有四个值都小于等于它的位置的 dp 值都已经被更新，所以只能使用中序遍历来完成 cdq 分治。最开始先按 $a$ 排序，那么在第一层 cdq 分治时，可以保证在 $[l,mid]$ 区间中的所有数的 $a$ 都小于等于 $[mid+1,r]$ 区间，那么对此时位于 $[l,mid]$ 区间中的数打上一个标记。根据 cdq 分治的原理，说明有标记的位置要对没有标记的位置做贡献并且有标记的位置的 $a$ 的值小于等于没有标记的位置。接着将原数组按 $b$ 排序，进入下一层 cdq 分治。同样按左右区间打上标记后，按 $c$ 排序，进入最后一层 cdq 分治计算贡献。

此时需要计算带有两个标记的位置对完全没有标记的位置的贡献。因为此时已经按 $c$ 排序，只需要用类似归并排序方式维护 $d$ 的顺序，那么此时就可按照 dp 式子来更新 dp 值了。

但是这样的写法由于维护的是中序遍历的 cdq 分治，所以需要额外排序，会增加一个 $\log$，还需要进行一些优化。

由于在做 cdq 分治时 $[l,r]$ 区间的长度较小时 $O(n^2)$ 的暴力有可能会比多层 cdq 分治更优。那么可以特判一下区间长度较小的情况，直接使用暴力来更新这部分的 dp 值。同时 cdq 分治内的排序要使用手写的归并排序来减小常数。

然后就可以通过本题了。
# AC code
```cpp
#include <bits/stdc++.h>

using namespace std;
const int N=5e4+5;
inline long long mx(long long a,long long b){
	return a>b?a:b;
}
int n,k;
long long ans[N];
struct node{
	int a,b,c,d,id,tmp,tmp1;
	long long w;
}z[N],a[N],b[N],c[N],d[N];
bool cmp(node a,node b){
	return a.a^b.a?a.a<b.a:a.b^b.b?a.b<b.b:a.c^b.c?a.c<b.c:a.d^b.d?a.d<b.d:a.w>b.w;
}
void memsort(int l,int r){
	if (!(l^r)) return ;
	int mid=l+r>>1;
	memsort(l,mid);memsort(mid+1,r);
	for (int i=l,j=l,k=mid+1;i<=r;i++){
		if ((k>r||c[j].d<=c[k].d)&&j<=mid){
			d[i]=c[j++];
		} else {
			d[i]=c[k++];
		}
	}for (int i=l;i<=r;i++){
		c[i]=d[i];
	}
}
void memsort1(int l,int r){
	if (!(l^r)) return ;
	int mid=l+r>>1;
	memsort1(l,mid);memsort1(mid+1,r);
	for (int i=l,j=l,k=mid+1;i<=r;i++){
		if ((k>r||b[j].c<=b[k].c)&&j<=mid){
			d[i]=b[j++];
		} else {
			d[i]=b[k++];
		}
	}for (int i=l;i<=r;i++){
		b[i]=d[i];
	}
}
void memsort2(int l,int r){
	if (!(l^r)) return ;
	int mid=l+r>>1;
	memsort2(l,mid);memsort2(mid+1,r);
	for (int i=l,j=l,k=mid+1;i<=r;i++){
		if ((k>r||a[j].b<=a[k].b)&&j<=mid){
			d[i]=a[j++];
		} else {
			d[i]=a[k++];
		}
	}for (int i=l;i<=r;i++){
		a[i]=d[i];
	}
}
void cdq2(int l,int r){
	if (!(l^r)) return ;
	if (r-l+1<=27){ 
		for (int i=l+1;i<=r;i++){
			for (int j=l;j<i;j++){
				if (b[j].a<=b[i].a&&b[j].b<=b[i].b&&b[j].d<=b[i].d){
					ans[b[i].id]=mx(ans[b[i].id],ans[b[j].id]+b[i].w);
				}
			}
		}return ;
	}
	int mid=l+r>>1;
	cdq2(l,mid);
	for (int i=l;i<=r;i++) c[i]=b[i];
	memsort(l,mid);memsort(mid+1,r);long long cnt=0;
	for (int i=l,j=l,k=mid+1;i<=r;i++){
		if ((k>r||c[j].d<=c[k].d)&&j<=mid){
			if (c[j].tmp1==1&&c[j].tmp==1) cnt=mx(cnt,ans[c[j].id]);
			j++;
		} else {
			if (!c[k].tmp&&!c[k].tmp1) ans[c[k].id]=mx(ans[c[k].id],cnt+c[k].w);
			k++;
		}
	}
	cdq2(mid+1,r);
}
void cdq1(int l,int r){
	if (!(l^r)) return ;
	if (r-l+1<=236){ 
		for (int i=l+1;i<=r;i++){
			for (int j=l;j<i;j++){
				if (a[j].a<=a[i].a&&a[j].c<=a[i].c&&a[j].d<=a[i].d){
					ans[a[i].id]=mx(ans[a[i].id],ans[a[j].id]+a[i].w);
				}
			}
		}return ;
	}
	int mid=l+r>>1;
	cdq1(l,mid);
	for (int i=l;i<=r;i++){
		b[i]=a[i];
		if (i<=mid) b[i].tmp1=1;
		else b[i].tmp1=0;
	}
	memsort1(l,r);cdq2(l,r);
	cdq1(mid+1,r);
}
void cdq(int l,int r){
	if (!(l^r)) return ;
	if (r-l+1<=827){ 
		for (int i=l+1;i<=r;i++){
			for (int j=l;j<i;j++){
				if (z[j].b<=z[i].b&&z[j].c<=z[i].c&&z[j].d<=z[i].d){
					ans[z[i].id]=mx(ans[z[i].id],ans[z[j].id]+z[i].w);
				}
			}
		}return ;
	}
	int mid=l+r>>1;
	cdq(l,mid);
	for (int i=l;i<=r;i++){
		a[i]=z[i];
		if (i<=mid) a[i].tmp=1;
		else a[i].tmp=0;
	}
	memsort2(l,r);cdq1(l,r);
	cdq(mid+1,r);
}
signed main(){
	ios::sync_with_stdio(0);
	cin>>n;
	for (int i=1;i<=n;i++){
		cin>>z[i].a>>z[i].b>>z[i].c>>z[i].d>>z[i].w;
	}sort(z+1,z+1+n,cmp);int tp=0;
	for (int i=1;i<=n;i++){
		if (z[i].a==z[i-1].a&&z[i].b==z[i-1].b&&z[i].c==z[i-1].c&&z[i].d==z[i-1].d){
			z[tp].w+=mx(0ll,z[i].w);
		} else z[++tp]=z[i],z[tp].id=tp;
	}n=tp;
	for (int i=1;i<=n;i++) z[i].id=i,ans[i]=z[i].w;
	cdq(1,n);long long as=INT_MIN;
	for (int i=1;i<=n;i++) as=mx(as,ans[i]);
	cout<<as;
	return 0;
}
```
