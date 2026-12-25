# P10633 BZOJ2989 数列 / BZOJ4170 极光

一个会经常见到的 trick，曼哈顿距离转切比雪夫距离。

先说切比雪夫距离的定义：

假设有两个点 $\left(x_1,y_1\right)$，$\left(x_2,y_2\right)$，他们的切比雪夫距离为 $\max(\lvert x_1-x_2\rvert,\lvert y_1-y_2\rvert)$。

曼哈顿距离与切比雪夫距离的转化：

假设有两个点 $\left(x_1,y_1\right)$，$\left(x_2,y_2\right)$，他们的曼哈顿距离为 $\lvert x_1-x_2\rvert+\lvert y_1-y_2\rvert$。

一个显然的结论 $\lvert a-b\rvert = \max(a-b,b-a)$，根据这个我们将曼哈顿距离拆开。

$$
dis=\max(x_1-x_2+y_1-y_2,x_1-x_2-y_1+y_2,x_2-x_1+y_1-y_2,x_2-x_1+y_2-y_1)
$$

也就是：

$$
\max \left(\lvert (x_1+y_1)-(x_2+y_2)\rvert,\lvert (x_1-y_1)-(x_2-y_2)\rvert \right)
$$

熟悉不，这就是 $(x_1+y_1,x_1-y_1),(x_2+y_2,x_2-y_2)$ 的切比雪夫距离。

所以我们可以这样来将这道题中的曼哈顿距离转换。

我们令转换以后的坐标为 $\left(x'_1,y'_1\right)$，题目中要求的曼哈顿距离小于 $K$ 就变成了切比雪夫距离小于 $K$，画一下图就可以发现，这是在寻找一个以 $\left(x'_1,y'_1\right)$ 为中心，以 $2\times K$ 为边长的正方形的覆盖点数。

可以使用二位前缀和类似的容斥，每询问一个点，就向这个正方形的四个角上填权值不同的点，然后进行统计即可，注意排序时修改要优先于查询（详细见代码），然后三维数点 cdq 分治解决即可，详细见代码。

不离散化记得范围开大一点。

### code

```c++
#include<bits/stdc++.h>
using namespace std;
const int N=4e5+5,maxn=8e5+5,OFFSET=4e5+2;
struct BIT{
	int tr[(maxn<<2)+6];
	void add(int x,int val){
		for(;x<=maxn;x+=(x&(-x))){
			tr[x]+=val;
		}
	}
	int query(int x){
		int res=0;
		while(x){
			res+=tr[x];
			x-=x&(-x);
		}
		return res;
	}
}tr;
struct node{
	int ID,x,y,t,val;
	bool operator<(const node &tmp)const{
		if(t!=tmp.t)return t<tmp.t;
		if(val==0&&tmp.val!=0) return true;
		if(val!=0&&tmp.val==0) return false;//修改一定要先于查询，否则查询会不完整
		return x<tmp.x;
	}
}pos[N];
bool cmpx(node x,node y){
	return x.x<y.x;
}
int abs(int x){return (x<0?-x:x);}
int n,q,a[N],idx,cc,ans[N];
void cdq(int l,int r){
	int mid=(l+r)>>1;
	if(l==r)return ;
	cdq(l,mid),cdq(mid+1,r);
	sort(pos+l,pos+mid+1,cmpx),sort(pos+mid+1,pos+r+1,cmpx);
	int j=l;
	for(int i=mid+1;i<=r;++i){
		while(j<=mid&&pos[j].x<=pos[i].x){
			if(pos[j].val==0)
				tr.add(OFFSET-pos[j].y,1);
			++j;
		}
		ans[pos[i].ID]+=pos[i].val*tr.query(OFFSET-pos[i].y);
	}
	for(int i=l;i<j;i++)
		if(pos[i].val==0)
			tr.add(OFFSET-pos[i].y,-1);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>q;
	int now=0;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		pos[++idx]={0,i+a[i],i-a[i],0,0};
	}
	for(int i=1;i<=q;i++){
		string s;cin>>s;
		int x,k;cin>>x>>k;
		if(s[0]=='M'){
			++now;a[x]=k;
			pos[++idx]={0,x+k,x-k,now,0};
		}
		else{
			++cc;
			int xx=x+a[x],yy=x-a[x];
			pos[++idx]={cc,xx+k,yy-k,now,1};
			pos[++idx]={cc,xx+k,yy+k+1,now,-1};
			pos[++idx]={cc,xx-k-1,yy+k+1,now,1};
			pos[++idx]={cc,xx-k-1,yy-k,now,-1};
		}
	}
	for(int i=1;i<=idx;i++)cout<<pos[i].x<<" "<<pos[i].y<<" "<<pos[i].ID<<"\n";
	sort(pos+1,pos+1+idx);
	cdq(1,idx);
	for(int i=1;i<=cc;i++)cout<<ans[i]<<"\n";
	return 0;
}
```
