简单题。

长度为奇数的部分是 trivial 的，~~读者自证不难~~。

先手一次操作一定只能消除一个 $0$，而后手一次操作可以将连续的两个 $1$ 变成 $0$ 或者简单的消除一个 $1$。因此，连续的两个 $1$ 需要后手一步加先手一步才能消失，贡献为 $0$；单个的 $1$ 需要后手一步消除，贡献为 $1$；单个的 $0$ 需要先手一步消除，贡献为 $-1$。当且仅当贡献为非负数时，先手能够取得胜利。其中连续两个 $1$ 的贡献为 $0$，因此把连续两个 $1$ 忽略不考虑，从而得到先手必胜等价于序列中**长度为奇数的 $1$ 连续段的个数**大于等于 **$0$ 的个数**。

然后去手动构造这个序列发现**长度为奇数的 $1$ 连续段的个数**本身就小于等于 **$0$ 的个数**加一。进一步的，**长度为奇数的 $1$ 连续段的个数**小于等于 **$0$ 的个数**。因此我们只需要使两者相等即可。

更进一步的，我们发现如果将序列两个两个分成一段，那么每一段一定是 $01$，$10$，$11$ 其中的一个，并且 $01$ 一定在 $10$ 之后。那么我们以两个为一个单位进行 DDP 即可。

::::info[code]
```cpp
#include<bits/stdc++.h>
#define B7 __int128
#define pb push_back
#define point pair<int,int>
#define U6 unsigned long long
#define x first
#define y second
#define Qin ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
#define mpr make_pair
using namespace std;void solve();void init();
void file(string s){freopen((s+".in").c_str(),"r",stdin);freopen((s+".out").c_str(),"w",stdout);}
int main(){Qin;init();int t,M=0;M?(cin>>t,0):t=1;while(t--)solve();return 0;}
#define int long long
const int inf=1e18,N_=100050,mod=998244353,P=1e9+7,N=1e6+50,N2=5050;
struct Query{
	int l,r,ans;
}Q[N];
char c[N];
struct Matrix{
	int a[2][2];
	int*operator[](int x){
		return a[x];
	}
	void print(){
		cout<<a[0][0]<<" "<<a[0][1]<<endl<<a[1][0]<<" "<<a[1][1]<<endl;
	}
}A[9],O,E;
void init(){}
Matrix trans(char a,char b){
	return A[3*(a-'0')+b-'0'];
}
Matrix operator*(Matrix A,Matrix B){
	Matrix C=O;
	for(int i=0;i<2;i++){
		for(int k=0;k<2;k++){
			for(int j=0;j<2;j++){
				C[i][j]+=A[i][k]*B[k][j];
				C[i][j]%=mod;
			}
		}
	}
	return C;
}
struct segmenttree{
	struct node{
		Matrix a;
		void down(Matrix t){
			a=t;
		}
	}t[N<<2];
	void pushup(int p){t[p].a=t[p<<1|1].a*t[p<<1].a;}
	void build(int p,int l,int r){
		if(l==r)return t[p].down(E);
		int m=(l+r)>>1;
		build(p<<1,l,m),build(p<<1|1,m+1,r);
		pushup(p);
	}
	void update(int p,int l,int r,int x,Matrix v){
		if(l>x||r<x)return;
		if(l==r&&l==x)return t[p].down(v);
		int m=(l+r)>>1;
		update(p<<1,l,m,x,v),update(p<<1|1,m+1,r,x,v);
		pushup(p);
	}
	Matrix query(int p,int l,int r,int L,int R){
		if(l>R||r<L)return E;
		if(L<=l&&r<=R)return t[p].a;
		int m=(l+r)>>1;
		return query(p<<1|1,m+1,r,L,R)*query(p<<1,l,m,L,R); 
	}
}T;
void solve(){
	int n,m;
	cin>>n>>m;
	for(int i=1;i<=n;i++)cin>>c[i],c[i]=(c[i]=='?'?'2':c[i]);
	for(int i=1;i<=m;i++){
		cin>>Q[i].l>>Q[i].r;
		int l=Q[i].l,r=Q[i].r;
        if(l==r)Q[i].ans=(c[l]!='0');
		else if((r-l+1)%2==1)Q[i].ans=0;
	}
	O[0][0]=O[0][1]=O[1][0]=O[1][1]=0;
	E=O,E[0][0]=E[1][1]=1;
	A[4]=E;
	A[0]=O;
	A[1]=O,A[1][1][1]=1;
	A[2]=A[1];
	A[3]=O,A[3][0][0]=A[3][1][0]=1;
	A[5]=E,A[5][0][0]=2,A[5][1][0]=1;
	A[6]=A[3];
	A[7]=E,A[7][1][1]=2;
	A[8]=A[7],A[8][0][0]=2,A[8][1][0]=1;
	T.build(1,1,n);
	for(int i=1;i<=n;i+=2){
		T.update(1,1,n,(i+1)/2,trans(c[i],c[i+1]));
		// cout<<c[i]<<c[i+1]<<":\n";
		// trans(c[i],c[i+1]).print();
	}
	for(int i=1;i<=m;i++){
		if(Q[i].l%2==1&&Q[i].r%2==0){
			int l=(Q[i].l+1)/2,r=(Q[i].r+1)/2;
			Matrix C=T.query(1,1,n,l,r);
			// cout<<Q[i].l<<" "<<Q[i].r<<endl;
			// C.print();
			Q[i].ans=C[1][0]+C[1][1];
		}
	}
	for(int i=2;i<=n;i+=2){
		T.update(1,1,n,i/2,trans(c[i],c[i+1]));
		// cout<<c[i]<<c[i+1]<<":\n";
		// trans(c[i],c[i+1]).print();
	}
	for(int i=1;i<=m;i++){
		if(Q[i].l%2==0&&Q[i].r%2==1){
			int l=Q[i].l/2,r=Q[i].r/2;
			Matrix C=T.query(1,1,n,l,r);
			// cout<<Q[i].l<<" "<<Q[i].r<<endl;
			// C.print();
			Q[i].ans=C[1][0]+C[1][1];
		}
	}
	for(int i=1;i<=m;i++)cout<<Q[i].ans%mod<<endl;
}
```

::::
