## 本题思路：
这道题我们发现把线段分成一段段单调区间答案最优，考虑怎么处理出来。

我们可以使用线段树，考虑两端区间拼在一起时会产生的贡献。容易发现当左线段的右端点为一段递减区间的右端点，右线段的左端点为一段递减区间的左端点，且左线段的右端点比右线段的左端点大的话，就可以把这两个区间合并，贡献就是两个端点相减。递增同理。

那么我们可以给每一个线段记录一个值 $k_{0/1, 0/1}$，分别表示左右端点在递减递增区间中的值，答案取最大值即可。
## 本题代码：
```cpp
#include<bits/stdc++.h>
#define int long long
#define mid (tr[p].l+tr[p].r)/2
using namespace std;
int a[1000005];
struct f{
	int l,r,add,ls,rs,sum,num[2][2];/*0为向下，1为向上*/
}tr[1000005*4];
void wei(f &x,f y,f z){
	x.sum=y.sum+z.sum;
	if(y.rs>=z.ls){
		x.sum=max(x.sum,max(y.num[1][0],y.num[0][0])+max(z.num[0][0],z.num[0][1])+y.rs-z.ls);
	}
	if(y.rs<=z.ls){
		x.sum=max(x.sum,max(y.num[1][1],y.num[0][1])+max(z.num[1][0],z.num[1][1])+z.ls-y.rs);
	}
	x.ls=y.ls;x.rs=z.rs;
	if(y.rs<=z.ls){
		x.num[1][1]=max(y.num[1][1]+z.num[1][1]+z.ls-y.rs,max(y.num[1][0]+z.num[1][1],max(y.num[1][1]+z.num[0][1],y.num[1][0]+z.num[0][1])));
		x.num[1][0]=max(y.num[1][1]+z.num[1][0]+z.ls-y.rs,max(y.num[1][0]+z.num[1][0],max(y.num[1][1]+z.num[0][0],y.num[1][0]+z.num[0][0])));
		x.num[0][1]=max(y.num[0][1]+z.num[1][1]+z.ls-y.rs,max(y.num[0][0]+z.num[1][1],max(y.num[0][1]+z.num[0][1],y.num[0][0]+z.num[0][1])));
		x.num[0][0]=max(y.num[0][1]+z.num[1][0]+z.ls-y.rs,max(y.num[0][0]+z.num[1][0],max(y.num[0][1]+z.num[0][0],y.num[0][0]+z.num[0][0])));
	}
	if(y.rs>=z.ls){
		x.num[1][1]=max(y.num[1][1]+z.num[1][1],max(y.num[1][0]+z.num[1][1],max(y.num[1][1]+z.num[0][1],y.num[1][0]+z.num[0][1]+y.rs-z.ls)));
		x.num[1][0]=max(y.num[1][1]+z.num[1][0],max(y.num[1][0]+z.num[1][0],max(y.num[1][1]+z.num[0][0],y.num[1][0]+z.num[0][0]+y.rs-z.ls)));
		x.num[0][1]=max(y.num[0][1]+z.num[1][1],max(y.num[0][0]+z.num[1][1],max(y.num[0][1]+z.num[0][1],y.num[0][0]+z.num[0][1]+y.rs-z.ls)));
		x.num[0][0]=max(y.num[0][1]+z.num[1][0],max(y.num[0][0]+z.num[1][0],max(y.num[0][1]+z.num[0][0],y.num[0][0]+z.num[0][0]+y.rs-z.ls)));	
	}
}
void wei1(int p,int k){tr[p].add+=k,tr[p].ls+=k,tr[p].rs+=k;}
void chuan(int p){
	wei1(p*2,tr[p].add),wei1(p*2+1,tr[p].add);
	tr[p].add=0;
}
void jianshu(int p,int l,int r){
	tr[p].l=l,tr[p].r=r;
	if(l==r){tr[p].ls=tr[p].rs=a[l];tr[p].num[1][0]=tr[p].num[0][1]=-1e18;return;}
	jianshu(p*2,l,mid),jianshu(p*2+1,mid+1,r);
	wei(tr[p],tr[p*2],tr[p*2+1]);
}
void xiugai(int p,int l,int r,int k){
	if(tr[p].l>=l&&tr[p].r<=r){wei1(p,k);return;}
	if(tr[p].add) chuan(p);
	if(l<=mid) xiugai(p*2,l,r,k);
	if(r>mid) xiugai(p*2+1,l,r,k);
	wei(tr[p],tr[p*2],tr[p*2+1]);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int n,q;cin>>n>>q;
	for(int i=1;i<=n;i++) cin>>a[i];
	jianshu(1,1,n);
	while(q--){
		int l,r,x;cin>>l>>r>>x;
		xiugai(1,l,r,x);
		cout<<tr[1].sum<<'\n';
	}
	return 0;
}
```
