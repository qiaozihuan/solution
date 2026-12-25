## 题面解释：
$3\times n+1$ 次机会区间改变正负号，交互库告诉你此时的最大子段和，尝试还原序列。
## 思路分析：
首先，我们考虑最特殊的情况：全非负。那么此时，最大子段和即为全局和，若反转两端的数，最大子段和减少的值即为反转的数的值。所以这种情况下，我们只用依次反转即可。次数为 $n$ 次。

在此基础上，我们尝试使其变为全非负。如果我们反转一个数后，最大子段和增加，那么我们一定是把一个负数变成了正数。如果我们反转一个数后，最大子段和减小，我们一定把一个正数变成了负数，且这个正数原来在最大子段里。

利用这个性质，我们可以通过变大则保留修改，变小则反回去，把最大子段覆盖范围内的数全部变为非负的。推广一下，如果我们从最大子段和往外扩展，就全变成非负了。

此时一共 $3\times n$ 次了，但是反回去这个操作，我们可以在反下一个时顺带一起做掉，所以总共 $2\times n$ 次。

那么我们只需要任意找到一个在最大子段和里的数，到这里一共需要 $3\times n$ 次。但是根据我丑陋的写法，初始时全局反转了两次求出初始最大子段和，两个端点又会被重复反一次，与中间被选中的数少反转的一次抵消后，总共 $3\times n+3$ 次。

这时候交了一发（实则是自以为对了），获得了 $99$ 分，有一个点用了 $3002$ 次，而要求是 $3001$ 次。

我们再看看有什么优化空间。注意到反转至全非负过程中最后一个点若为负会被反回去，而查询时又反了一次。这两次抵消，提前记录，极限情况下就只需要 $3001$ 次了。虽然卡的很死，还是过了。（实则可能卡不到 $3001$，只会到 $3000$？我不清楚了。
## AC Code:
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e3+10;
int n,cnt[N],a[N];
int qry(int l,int r){
	cout<<"? "<<l<<' '<<r<<' '<<flush;
	cnt[l]++;if(l^r)cnt[r]++;
	int x;cin>>x;return x;
}
void print(){
	cout<<"! ";
	for(int i=1;i<=n;i++)
		cout<<a[i]*pow(-1,cnt[i]-1)<<' ';
	cout<<'\n'<<flush;
}
void solve(){
	cin>>n;qry(1,n);
	int lst=qry(1,n),k=0,p;
	for(int i=1;i<=n;i++)cnt[i]=0,a[i]=0;
	if((p=qry(1,1))!=lst)k=1;
	for(int i=2,x;i<=n&&!k;i++)
		if((p=qry(i-1,i))!=lst){k=i;break;}
	if(!k)print();bool bk=0;
	if(p>=lst)lst=p;else bk=1;
	for(int i=k-1;i>0;i--)
		if((p=qry(i,i+bk))>=lst)lst=p,bk=0;
		else bk=1;
	if(bk)qry(1,1),bk=0;
	for(int i=k+1;i<=n;i++)
		if((p=qry(i-bk,i))>=lst)lst=p,bk=0;
		else bk=1;
	if(bk)a[n]=lst-p,lst=lst-a[n];
	for(int i=n-bk;i;i--)
		a[i]=lst-qry(i,i),lst=lst-a[i];
	print();
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	int T;cin>>T;
	while(T--)solve();
	return 0;
}
```
