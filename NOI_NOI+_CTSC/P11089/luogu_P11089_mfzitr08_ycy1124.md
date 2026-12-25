感谢 @[lyh0217](luogu://user/555798) 大手子对本题思路的讲解。
### 思路
首先容易注意到删除是会对后面的数造成影响的。因此可以考虑从后往前删，这样子没有后效性。注意到当我们操作完一段后缀 $i\sim n$ 的所有操作后，最后得到一个字典序最小的子串一定是最优的。证明：你考虑当前得到的是最小子串，操作前面的实际上就是将前缀与后缀拼上，而你当前得到的实际上就是最小的后缀，因此最优。
  
考虑如何实现。假设我们操作完了 $i+1\sim n$，现在要考虑加入 $i$ 之后的最小串。我们发现加入 $i$ 之后也只会删掉上一个串的一段前缀，而我们又知道，如果当加入 $i+1$ 时就能删掉一段前缀 $i+2\sim x$ 使子串更小，那么一定会删掉。也就是说，对于所有原本就能删掉的前缀 $i+1\sim x$，如果他没有被删掉，那么删掉 $i\sim x$ 一定是不优的。因此，我们只需要考虑有哪些新的前缀可以被删掉，然后找到一个删掉后最小的串进行这个操作。可以用二分加哈希实现。由于每个位置只会在第一次可以被删掉时判断，因此我们判断的次数是 $O(n)$ 的。总复杂度 $O(n\log n)$。
### 代码
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int K=30,N=5e5+5,P=131,MOD=998244353;
int n,k,a[N],Hash[N],tot,base[N],ans[N],tmp,w[N];
stack<int>q;
bool vis[K][K];
bool check(int x,int y){
	int l=1,r=x,res=0;
	while(l<=r){
		int mid=(l+r>>1);
		if((Hash[x]-Hash[x-mid]*base[mid]%MOD+MOD)%MOD==(Hash[y]-Hash[y-mid]*base[mid]%MOD+MOD)%MOD){
			res=mid+1;
			l=mid+1;
		}
		else{
			r=mid-1;
			res=mid;
		}
	}
	if(res==0)
		return 1;
	return w[x-res+1]<w[y-res+1];
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>k>>n;
	base[0]=1;
	for(int i=1;i<=n;i++)
		base[i]=base[i-1]*P%MOD;
	for(int i=0;i<k;i++){
		for(int j=0;j<k;j++){
			char ch;
			cin>>ch;
			vis[i][j]=ch-'0';
		}
	}
	for(int i=1;i<=n;i++){
		char ch;
		cin>>ch;
		a[i]=ch-'a';
	}
	for(int i=n;i>=1;i--){
		int id=tot;
		while(q.size()&& vis[a[i]][w[q.top()]]){
			if(check(q.top()-1,id))
				id=q.top()-1;
			q.pop();
		}
		tot=id;
		w[++tot]=a[i];
		Hash[tot]=(Hash[tot-1]*P+a[i]+1)%MOD;
		q.push(tot);
	}
	for(int i=tot;i>=1;i--)
		cout<<char('a'+w[i]);
	return 0;
}
```
