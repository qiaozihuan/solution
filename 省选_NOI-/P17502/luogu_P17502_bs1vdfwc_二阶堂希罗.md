一直操作一个位置，其每次操作的贡献一定不会减小，于是所有的 $k$ 次操作都应该给一个位置。

我们先计算出来操作前的答案，接下来的贡献部分相当于有一个 $01$ 串，其中 $1$ 的部分是初始受伤害的部分，每次使一个连续 $1$ 段往后延伸一格，贡献是这个段的长度 $+1$。

那这个也很好做，双指针维护对一个连续 $1$ 段进行 $k$ 次操作后右端点会到哪个连续 $1$ 段，答案可以直接维护。时间复杂度最后是 $O(n\log n)$，复杂度瓶颈在排序部分。

下为代码：

::::info[代码]
```cpp
#include<iostream>
#include<cstdio>
#include<algorithm>
#define int long long
using namespace std;
int t,n,m,k,sumd[1000005],sumans1[1000005],sumans2[1000005];
struct node{
	int pos,len;
}p[1000005],q[1000005];
bool cmp(node x,node y){
	if(x.pos==y.pos) return x.len>y.len;
	return x.pos<y.pos;
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);
	cin>>t;
	while(t--){
		cin>>n>>k;m=0;
		for(int i=1;i<=n;i++) cin>>p[i].len;
		for(int i=1;i<=n;i++) cin>>p[i].pos;
		sort(p+1,p+n+1,cmp);
		int sum=0;
		for(int i=1;i<=n;i++){
			if(i>1&&q[m].pos+q[m].len>p[i].pos) sum+=(q[m].pos+q[m].len+p[i].len-p[i].pos)*(q[m].pos+q[m].len+p[i].len-p[i].pos+1)/2-(q[m].pos+q[m].len-p[i].pos)*(q[m].pos+q[m].len-p[i].pos+1)/2,q[m].len+=p[i].len;
			else sum+=p[i].len*(p[i].len+1)/2,q[++m]=p[i];
		}
		q[m+1].len=0,q[m+1].pos=2e9+1;
		for(int i=1;i<=m;i++){
			sumd[i]=sumd[i-1]+q[i+1].pos-q[i].pos-q[i].len;
			sumans1[i]=sumans1[i-1]+(q[i+1].pos+q[i].pos+q[i].len+1)*(q[i+1].pos-q[i].pos-q[i].len);
			sumans2[i]=sumans2[i-1]+(q[i+1].pos-q[i].pos-q[i].len);			
		}
		int r=0,ans=0;
		for(int l=1;l<=m;l++){
			while(r<m&&sumd[r+1]-sumd[l-1]<=k) r++;
			int res=0;
			res+=(sumans1[r]-sumans1[l-1])/2-q[l].pos*(sumans2[r]-sumans2[l-1]);
			int cnt=k-(sumd[r]-sumd[l-1]);
			res+=(q[r+1].pos+q[r+1].len-q[l].pos+1+q[r+1].pos+q[r+1].len-q[l].pos+cnt)*cnt/2;
			ans=max(ans,res); 
		}
		cout<<ans+sum<<'\n';
	}
	return 0;
}
```
::::
