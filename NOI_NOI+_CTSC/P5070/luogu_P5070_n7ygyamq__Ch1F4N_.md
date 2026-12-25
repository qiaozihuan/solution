考虑一下加入一个数后，我们会合并这个数两侧的极长连续段，假若想要这个过程对答案有影响，那么说明要么两侧极长连续段长度不大于 $10$，被合并后会把原来的一个贡献删去，要么合并出的新连续段长度不大于 $10$ 会增加贡献，也就是假若加入的数是 $x$，我们只关心 $[x-11,x+11]$ 内的数，因为假若 $[x-11,x-1],[x+1,x+11]$ 内不存在段点，就说明不管是被消去的段还是合并出的段长度都大于 $10$，对答案没有影响。

但是刚才只是对于一个集合的分析，问题是询问区间，考虑去扫描线，向右移动右端点时，假若加入了数 $x$，我们把 $[x-11,x+11]$ 内的数最后一次出现的位置找出来，相邻两个位置之间的所有位置变化是相同的，我们直接用树状数组维护下对区间的修改，计算一个区间的变化量可以直接暴力，不妨令 $k$ 为最大需要回答的极长连续段长度，时间复杂度 $O(n \times k \times (k+\log n))$。


```cpp
#include<bits/stdc++.h>
using namespace std;
//#define int long long
//#define lowbit(x) (x&(-x))
//#define bp push_back
//#define sz size
//#define cl clear
const int maxn = 1e6+114;
short tr[maxn][11];
int lst[maxn];
int n,m;
int L[maxn];
vector<int> R[maxn];
int a[maxn];
string ans[maxn];
void add(int u,int c,int ty){
	while(u<maxn){
		tr[u][ty]=(tr[u][ty]+c)%10;
		u+=(u&(-u));
	}
}
short ask(int u,int ty){
	short res=0;
	while(u>0) res=(res+tr[u][ty])%10,u-=(u&(-u));
	return res;
}
pair<int,int> stk[maxn];
int tp;
int vis[maxn];
bool cmp(pair<int,int> x,pair<int,int> y){
	return x>y;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=m;i++){
		int r;
		cin>>L[i]>>r;
		R[r].push_back(i);
	}
	for(int i=1;i<=n;i++){
		for(int j=max(1,a[i]-11);j<=min(1000000,a[i]+11);j++){
			if(lst[j]!=0) stk[++tp]=make_pair(lst[j],j);
		}
		sort(stk+1,stk+tp+1,cmp);
		if(tp==0){
			add(1,1,1);
			add(i+1,9,1);
		}else{
			add(stk[1].first+1,1,1);
			add(i+1,9,1);
			stk[++tp]=make_pair(0,0);
			for(int j=1;j<tp;j++){
				//[stk[j+1].first+1,stk[j].first]
				int l=0,r=0;
				vis[stk[j].second]=1;
				if(stk[j].second==a[i]) break;
				int x=a[i];
				while(x-1>=1&&vis[x-1]==1) x--,l++;
				x=a[i];
				while(x+1<=1000000&&vis[x+1]==1) x++,r++;
				if(l>=1&&l<=10) add(stk[j+1].first+1,9,l),add(stk[j].first+1,1,l);
				if(r>=1&&r<=10) add(stk[j+1].first+1,9,r),add(stk[j].first+1,1,r);
				if(l+r+1<=10) add(stk[j+1].first+1,1,l+r+1),add(stk[j].first+1,9,l+r+1);
			}
			for(int j=1;j<=tp;j++) vis[stk[j].second]=0;
			tp=0;
		}
		lst[a[i]]=i;
		for(int id:R[i]){
			for(int j=1;j<=10;j++) ans[id]+=(char)(ask(L[id],j)+'0');
		}
	}
	for(int i=1;i<=m;i++) cout<<ans[i]<<'\n';
	return 0;
}
```
