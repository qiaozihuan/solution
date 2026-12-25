力竭了。

显然值域为 $[0,3]\cap\mathbb{Z}$，这十分的小啊，我们需要利用这个性质。

一个数 $op$ 在是某个区间 $[l,r]$ 的绝对众数，意味着 $cnt_{op,[l,r]}>\max_{i=0,i\neq op}^3cnt_{i,[l,r]}$。不妨设 $op=0$。我们定义 $3$ 个前缀和数组 $sum_1,sum_2,sum_3$。$sum_x$ 表示将 $0$ 看作 $1$，$x$ 看作 $-1$，其余看作 $0$ 的前缀和。显然一个 $op$ 能作为绝对众数的区间，$op$ 的数量一定比其他数都大。于是我们将原问题转化为对任意 $i\in[1,3]$，$sum_{i,r}>sum_{i,l-1}$。对于其余的 $op$ 同理。

发现这玩意可以四维偏序，对于 $i\in[0,n]$ 的 $(i,sum_{1,i},sum_{2,i},sum_{3,i})$，如果 $i$ 作为这个区间的左端点，那么需要找到最大的右端点 $j$ 满足这四个维度全部大于 $i$。

显然上 CDQ 套 CDQ 即可，外层 CDQ 处理 $a$，内层 CDQ 处理 $b$，以 $c$ 为下标维护 $id$ 最小值的权值树状数组，在内层 CDQ 用归并即可做到 $O(n\log^2n)$。

注意偏序关系是**严格大于**。


```cpp
#include<bits/stdc++.h>
#define lowbit(x) (x&-x)
using namespace std;
int c[2][200005],tim[2][200005];//树状数组+时间戳
int cur;
void update(int op,int x,int k){
	x+=100001;//偏移量，因为sum可负
	for(int i=x;i<=200001;i+=lowbit(i)){
		if(tim[op][i]!=cur)tim[op][i]=cur,c[op][i]=k;
		else c[op][i]=min(c[op][i],k);
	}
}
int query(int op,int x){
	x+=100001;
	int res=1e9;
	for(int i=x;i;i-=lowbit(i)){
		if(tim[op][i]==cur)res=min(res,c[op][i]);
	}
	return res;
}
int n,a[100005];
int sum[3][100005];
struct node{
	int id,a,b,c;
	int opid,opa;
}bas1[100005],bas2[100005],tmp[100005];
bool cmpa(node x,node y){
	if(x.a==y.a)return x.opid<y.opid;
	return x.a<y.a;
}
int ans;
void CDQ2(int l,int r){
	if(l==r)return;
	int mid=(l+r)/2;
	CDQ2(l,mid);
	CDQ2(mid+1,r);
	int len=r-l+1;
	int i=l,j=mid+1,ncnt=0;
	int lmxa=-1e9;
	for(;i<=mid&&j<=r;){
		if(bas2[i].b<=bas2[j].b){
			tmp[++ncnt]=bas2[i];
			tmp[ncnt].opa=0;
			lmxa=max(lmxa,bas2[i].a);
			i++;
		}else{
			tmp[++ncnt]=bas2[j];
			tmp[ncnt].opa=1;
			j++;
		}
	}
	while(i<=mid){
		tmp[++ncnt]=bas2[i];
		tmp[ncnt].opa=0;
		lmxa=max(lmxa,bas2[i].a);
		i++;
	}
	while(j<=r){
		tmp[++ncnt]=bas2[j];
		tmp[ncnt].opa=1;
		j++;
	}//按b归并
	cur++;
	for(int i=1;i<=len;){
		int l=i,r=i;
		while(r+1<=len){
			if(tmp[r+1].b==tmp[r].b)r++;
			else break;
		}//求 b 相同的 [l,r]
		for(int j=l;j<=r;j++){//由于这一堆点 b 相同，所以必须先查询再加点，不能让同 b 的点对查询产生影响
			if(tmp[j].opa==1&&tmp[j].opid==1){//查询
				if(tmp[j].a==lmxa)ans=max(ans,tmp[j].id-query(0,tmp[j].c-1));
				else ans=max(ans,tmp[j].id-min(query(0,tmp[j].c-1),query(1,tmp[j].c-1)));
			}
		}
		for(int j=l;j<=r;j++){
			if(tmp[j].opa==0&&tmp[j].opid==0){//加点
				if(tmp[j].a==lmxa)update(1,tmp[j].c,tmp[j].id);
				else update(0,tmp[j].c,tmp[j].id);
			}
		}
		i=r+1;
	}
	for(int i=l;i<=r;i++)bas2[i]=tmp[i-l+1];
}
void CDQ1(int l,int r){
	if(l==r)return;
	int mid=(l+r)/2;
	CDQ1(l,mid);
	CDQ1(mid+1,r);
	for(int i=l;i<=mid;i++)bas2[i]=bas1[i],bas2[i].opid=0;
	for(int i=mid+1;i<=r;i++)bas2[i]=bas1[i],bas2[i].opid=1;
	sort(bas2+l,bas2+r+1,cmpa);//按a排序，应该归并也行，不过不重要反正套两层 CDQ 两个 log 免不了
	CDQ2(l,r);
}
signed main(){
	freopen("nan.in","r",stdin);
	freopen("nan.out","w",stdout);
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i];
	for(int op=0;op<=3;op++){
		for(int i=0;i<=200001;i++)c[0][i]=c[1][i]=0;
		ans=0;
		bas1[0]={0,0,0,0,0,0};
		for(int i=1;i<=n;i++){
			if(a[i]==op)sum[0][i]=sum[0][i-1]+1,sum[1][i]=sum[1][i-1]+1,sum[2][i]=sum[2][i-1]+1;
			else{
				if(op==0){
					if(a[i]==1)sum[0][i]=sum[0][i-1]-1,sum[1][i]=sum[1][i-1],sum[2][i]=sum[2][i-1];
					else if(a[i]==2)sum[0][i]=sum[0][i-1],sum[1][i]=sum[1][i-1]-1,sum[2][i]=sum[2][i-1];
					else sum[0][i]=sum[0][i-1],sum[1][i]=sum[1][i-1],sum[2][i]=sum[2][i-1]-1;
				}else if(op==1){
					if(a[i]==0)sum[0][i]=sum[0][i-1]-1,sum[1][i]=sum[1][i-1],sum[2][i]=sum[2][i-1];
					else if(a[i]==2)sum[0][i]=sum[0][i-1],sum[1][i]=sum[1][i-1]-1,sum[2][i]=sum[2][i-1];
					else sum[0][i]=sum[0][i-1],sum[1][i]=sum[1][i-1],sum[2][i]=sum[2][i-1]-1;
				}else if(op==2){
					if(a[i]==0)sum[0][i]=sum[0][i-1]-1,sum[1][i]=sum[1][i-1],sum[2][i]=sum[2][i-1];
					else if(a[i]==1)sum[0][i]=sum[0][i-1],sum[1][i]=sum[1][i-1]-1,sum[2][i]=sum[2][i-1];
					else sum[0][i]=sum[0][i-1],sum[1][i]=sum[1][i-1],sum[2][i]=sum[2][i-1]-1;
				}else{
					if(a[i]==0)sum[0][i]=sum[0][i-1]-1,sum[1][i]=sum[1][i-1],sum[2][i]=sum[2][i-1];
					else if(a[i]==1)sum[0][i]=sum[0][i-1],sum[1][i]=sum[1][i-1]-1,sum[2][i]=sum[2][i-1];
					else sum[0][i]=sum[0][i-1],sum[1][i]=sum[1][i-1],sum[2][i]=sum[2][i-1]-1;
				}
			}
			bas1[i]={i,sum[0][i],sum[1][i],sum[2][i],0,0};
		}
		CDQ1(0,n);
		cout<<ans<<" ";
	}
	cout<<"\n";
}
```
