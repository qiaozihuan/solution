场上 30min 会了然后切了。

不难发现，要用单调栈处理出左右等级大于或等于当前 $L_i$ 的第一个车站。然后倍增处理出在 **恰好** 停靠 $2^k$ 次站台时能够到达的最左、最右车站。

然后暴力倍增 $x$ 求出可达范围，$y$ 也求出可达范围与 $x$ 有交即可即可。

:::success[code]
```cpp
const int N=5e5+5;
int lv[N],l[20][N],r[20][N];
int n,q,k;
stack<int> s;
inline int qry(int x,int y){
	if(x==y) return 0;
	if(x>y) swap(x,y);
	ll ans=0;
	int lx=x,rx=x;
	foR(i,19,0){
		int nl=min(l[i][lx],l[i][rx]),nr=max(r[i][lx],r[i][rx]);
		if(nr<y){
			ans+=1ll<<i;
			lx=nl,rx=nr;
		}
	}
	int ly=y,ry=y;
	foR(i,19,0){
		int nl=min(l[i][ly],l[i][ry]),nr=max(r[i][ly],r[i][ry]);
		if(nl>rx){
			ans+=1ll<<i;
			ly=nl,ry=nr;
		}
	}
	return ans;
}
void MAIN(){
	cin>>n>>q>>k;
	For(i,1,n) cin>>lv[i];
	For(i,1,n){
		while(!s.empty()&&lv[s.top()]<lv[i]) s.pop();
		if(!s.empty())l[0][i]=s.top();
		else l[0][i]=1;
		s.push(i);
	}
	while(!s.empty()) s.pop();
	foR(i,n,1){
		while(!s.empty()&&lv[s.top()]<lv[i]) s.pop();
		if(!s.empty())r[0][i]=s.top();
		else r[0][i]=n;
		s.push(i);
	}
	For(i,1,19)For(j,1,n) l[i][j]=min(l[i-1][l[i-1][j]],l[i-1][r[i-1][j]]),r[i][j]=max(r[i-1][l[i-1][j]],r[i-1][r[i-1][j]]); 
	while(q--){
		int x,y;
		cin>>x>>y;
		cout<<qry(x,y)<<endl;
	}
}
```
:::
