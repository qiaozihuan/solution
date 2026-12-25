纯恶心人的题。

### 思路

考虑暴力 dp，设 $dp_{i,S}$ 表示转移到第 $i$ 列，当前这一列的状态为 $S$，$1$ 表示有瓷砖，的方案数，转移时直接大力分讨。

$S=0$ 上一行所有情况都可以转移到。

$S=1,S=2,S=4,S=5$ 上一行对应位置必须为空。

$S=3,S=6$ 可以和上一行对应，也可以单独放。

$S=7$ 可以三行都和上一行对应，第一行和第三行可以分别和上一行对应，剩下两行可以放一个竖着的瓷砖。

容易发现可以 ddp，然后做完了。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
const int mod=1e9+7;
using namespace std;
//#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
//char buf[1<<23],*p1=buf,*p2=buf;
int read(){char c=getchar();int p=0,flg=1;while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,m,a[30010];
struct Matrix{
	int a[8][8];
	int*operator[](int x){return a[x];}
	Matrix(){memset(a,0,sizeof(a));}
	Matrix operator*(Matrix b){Matrix res;for(int i=0;i<8;i++) for(int j=0;j<8;j++) for(int k=0;k<8;k++) (res[i][j]+=a[i][k]*b[k][j]%mod)%=mod;return res;}
};
struct seg{int l,r;Matrix x;}t[120010];
#define lson now<<1
#define rson now<<1|1
Matrix get(int x){
	Matrix res;if(x==n) return res;
	for(int i=0;i<8;i++) res[i][0]=1;
	if(!(a[x+1]&1)&&!(a[x]&1)) res[0][1]=res[2][1]=res[4][1]=res[6][1]=1;
	if(!(a[x+1]&2)&&!(a[x]&2)) res[0][2]=res[1][2]=res[4][2]=res[5][2]=1;
	if(!(a[x+1]&3)){
		for(int i=0;i<8;i++) res[i][3]=1;
		if(!(a[x]&3)) res[0][3]=res[4][3]=2;
	}if(!(a[x+1]&4)&&!(a[x]&4)) res[0][4]=res[1][4]=res[2][4]=res[3][4]=1;
	if(!(a[x+1]&5)&&!(a[x]&5)) res[0][5]=res[2][5]=1;
	if(!(a[x+1]&6)){
		for(int i=0;i<8;i++) res[i][6]=1;
		if(!(a[x]&6)) res[0][6]=res[1][6]=2;
	}if(!(a[x+1]&7)){
		if(!(a[x]&7)) res[0][7]++;
		if(!(a[x]&1)) res[0][7]++,res[2][7]++,res[4][7]++,res[6][7]++;
		if(!(a[x]&4)) res[0][7]++,res[1][7]++,res[2][7]++,res[3][7]++;
	}return res;
}
void build(int now,int l,int r){
	t[now]={l,r};if(l==r){t[now].x=get(l);return ;}
	int mid=(l+r)>>1;build(lson,l,mid);build(rson,mid+1,r);t[now].x=t[lson].x*t[rson].x;
}
void modify(int now,int x){
	if(t[now].l==t[now].r){t[now].x=get(x);return ;}
	int mid=(t[now].l+t[now].r)>>1;if(x<=mid) modify(lson,x);else modify(rson,x);t[now].x=t[lson].x*t[rson].x;
}
Matrix query(int now,int l,int r){
	if(l<=t[now].l&&t[now].r<=r) return t[now].x;
	int mid=(t[now].l+t[now].r)>>1;if(r<=mid) return query(lson,l,r);if(mid<l) return query(rson,l,r);return query(lson,l,r)*query(rson,l,r);
}
signed main(){
	n=read();m=read();for(int i=1;i<=3;i++){string s;cin>>s;for(int j=1;j<=n;j++) if(s[j-1]=='x') a[j]|=1<<i-1;}build(1,1,n);
	while(m--){
		int opt=read(),x=read(),y=read();
		if(!(opt^1)){a[y]^=1<<x-1;modify(1,y);if(y^1) modify(1,y-1);}
		else{
			Matrix res;res[0][0]=1;if(!(a[x]&3)) res[0][3]=1;if(!(a[x]&6)) res[0][6]=1;
			if(x<y) res=res*query(1,x,y-1);int sum=0;for(int i=0;i<8;i++) (sum+=res[0][i])%=mod;cout<<sum<<'\n';
		}
	}
	return 0;
}
```
