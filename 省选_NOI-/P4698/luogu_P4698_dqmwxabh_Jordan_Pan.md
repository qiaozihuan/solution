## 0

把偏序关系藏在数据范围里，出题人是有什么心事吗……（

## 1

枚举房间，把订单的收益塞到堆里，贪心地取出符合条件的最大收益订单。由于房间具有单调性质，这是对于每个房间的最优匹配。双指针跑一遍，最后最大的 $o$ 个就是答案。

时间复杂度 $O(n \log n)$。

## 2

~~~cpp
#include<cstdio>
const int rSiz=1<<21;
char rBuf[rSiz],*p1=rBuf,*p2=rBuf;
#define gc() (p1==p2&&(p2=(p1=rBuf)+ \
	fread(rBuf,1,rSiz,stdin),p1==p2)?EOF:*p1++)
template<class T>void rd(T&x){
	char ch=gc();
	for(;ch<'0'||ch>'9';ch=gc());
	for(x=0;ch>='0'&&ch<='9';ch=gc())
		x=(x<<1)+(x<<3)+(ch^48);
}
#define fr(x) \
	freopen(#x".in","r",stdin); \
	freopen(#x".out","w",stdout);
#include<algorithm>
#include<queue>
const int _=5e5+5;
int n,m,k;
struct node{
	int num,val;
	bool operator < (const node y)const{
		if(num==y.num)return val<y.val;
		return num<y.num;
	}
}a[_],b[_];
std::priority_queue<int>q,ansq;
long long ans;
int main(){
//	fr(arrange);
	rd(n);rd(m);rd(k);
	for(int i=1;i<=n;i++)rd(a[i].val),rd(a[i].num);
	for(int i=1;i<=m;i++)rd(b[i].val),rd(b[i].num);
	std::sort(a+1,a+n+1);std::sort(b+1,b+m+1);
	for(int i=1,j=1;i<=n;i++){
		for(;j<=m&&b[j].num<=a[i].num;)q.push(b[j++].val);
		if(q.empty()||q.top()<=a[i].val)continue;
		ansq.push(q.top()-a[i].val);q.pop();
	}
	for(int i=1;!ansq.empty()&&i<=k;i++)
		ans+=ansq.top(),ansq.pop();
	printf("%lld",ans);
	return 0;
}
~~~
