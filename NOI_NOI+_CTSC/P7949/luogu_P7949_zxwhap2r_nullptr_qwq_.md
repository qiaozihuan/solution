加强到环排列。

考虑构造差分要求总和为 $0$ 且不存在非全集的区间和为 $0$，手玩出 $k=1$ 的解，然后将 $2^i$ 换成所有 $n$ 位二进制数中 popcount 等于 $k$ 构成的线性基即可。猜测有解条件就是线性基满秩。

$k=1$：考虑当前剩余位置中所有奇数位置设成当前值，然后递归直到剩 $4$ 个位置，比如 $n=4$ 的解为 $[0,1,0,2,0,1,0,3,0,1,0,2,0,1,0,3]$。

``` cpp
int n,k;
int diff[maxn],bas[30];
bool ins(int x){
	dF(i,n-1,0)if((x>>i)&1){
		if(!bas[i])return bas[i]=x,1;
		x^=bas[i];
	}
	return 0;
}
void solve(){
	cin>>n>>k;
	vector<int>pos,qaq;
	F(i,1,1<<n)pos.push_back(i);
	F(s,0,(1<<n)-1)if(__builtin_popcount(s)==k){
		if(!ins(s))continue;
		qaq.push_back(s);
	}
	if(SZ(qaq)<n)return cout<<"0\n",void();
    if(n==1)return cout<<"1\n0 1\n",void();
	for(int c=0;!pos.empty();++c){
		if(SZ(pos)==4){
			diff[pos[0]]=diff[pos[2]]=qaq[c];
			diff[pos[1]]=diff[pos[3]]=qaq[c+1];
			break;
		}
		vector<int>nxt;
		F(i,0,SZ(pos)-1)
			if(i&1)nxt.push_back(pos[i]);
			else diff[pos[i]]=qaq[c];
		nxt.swap(pos);
	}
	int cur=0;
    cout<<1<<'\n';
	F(i,1,1<<n)cur^=diff[i],cout<<cur<<' ';
    cout<<'\n';
}
```
