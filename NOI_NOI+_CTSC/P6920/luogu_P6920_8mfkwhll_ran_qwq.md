XP 真会搬题，模拟赛搬道大模拟。

---
题面写得比答辩还难看，简化一下题意：

有一个显示连续 $24$ 小时制中 $n$ 分钟的电子表，判断每个段是常灭、常亮、正常还是无法判断。

$n\le100$。

---
以下讨论的格子都在段上。

首先，如果一个格子在显示时间中永远灭，那么它有可能常灭；如果永远亮，那么它有可能常亮。

接着预处理所有时间的正确的表。

枚举开始时间，比较显示的表与正确的表。

如果显示的格子和正确的对应格子不同，且没有常灭、常亮的可能，表明开始时间不合法。

---
具体实现看代码：

```cpp
#include<bits/stdc++.h>
#define ri register
#define il inline
#define cs const
#define ui unsigned int
#define ll long long
#define ull unsigned ll
#define lll __int128
#define ulll unsigned lll
#define db double
#define ldb long double
#define op operator
#define sct struct
#define pii pair<int,int>
#define pll pair<ll,ll>
#define vi vector<int>
#define gi greater<int>
#define pqi priority_queue<int>
#define fir first
#define sec second
#define gc getchar
#define pc putchar
#define mst(arr,val) memset(arr,val,sizeof arr)
#define mcp(arr,val) memcpy(arr,val,sizeof arr)
#define pb push_back
#define lb lower_bound
#define ub upper_bound
#define uq unique
#define us using
#define nsp namespace
us nsp std;
cs int N=110,M=10,K=25,INF=0x3f3f3f3f;cs ll INFll=0x3f3f3f3f3f3f3f3f;
nsp FIO {
	il int rd() {int x=0,f=1;char ch=gc();while(ch<'0'||ch>'9') {if(ch=='-') f=-1;ch=gc();}while(ch>='0'&&ch<='9') x=x*10+ch-'0',ch=gc();return x*f;}
	il ll rdll() {ll x=0;int f=1;char ch=gc();while(ch<'0'||ch>'9') {if(ch=='-') f=-1;ch=gc();}while(ch>='0'&&ch<='9') x=x*10+ch-'0',ch=gc();return x*f;}
	il void wr(int x) {if(x<-2147483647) {printf("-2147483648");return;}if(x<0) {pc('-'),wr(-x);return;}if(x<10) {pc(x+'0');return;}wr(x/10),pc(x%10+'0');}
	il void wrll(ll x) {if(x<-9223372036854775807) {printf("-9223372036854775808");return;}if(x<0) {pc('-'),wrll(-x);return;}if(x<10) {pc(x+'0');return;}wrll(x/10),pc(x%10+'0');}
	il void wr(int x,char *s) {wr(x),printf("%s",s);}
	il void wrll(ll x,char *s) {wrll(x),printf("%s",s);}
}us nsp FIO;
int n,ok,a[M][K],b[M][K],d[M][K],f[M][K],g1[M][K],g2[M][K],g3[M][K];char s[M][K],ch[N][M][K],t[K][N][M][K];
void QwQ() {
	n=rd();
	for(int i=1;i<=n;i++) for(int j=1;j<=7;j++) {
		string s;cin>>s,s=" "+s;
		for(int k=1;k<=21;k++) ch[i][j][k]=s[k];
	}
	for(int i=1;i<=7;i++) for(int j=1;j<=21;j++) {
		a[i][j]=b[i][j]=1;
		for(int k=1;k<=n;k++) a[i][j]&=ch[k][i][j]=='.',b[i][j]&=ch[k][i][j]=='X';
		f[i][j]=i%3==1&&(j==2||j==3||j==7||j==8||j==14||j==15||j==19||j==20)||i%3!=1&&(j==1||j==4||j==6||j==9||j==13||j==16||j==18||j==21)||(i==3||i==5)&&j==11;
	}
	for(int i=0;i<24;i++) for(int j=0;j<60;j++) {
		for(int k=1;k<=7;k++) for(int l=1;l<=21;l++) s[k][l]='.';
		int x=i/10,y=i%10,p=j/10,q=j%10;s[3][11]=s[5][11]='X';
		if(x==1) s[2][4]=s[3][4]=s[5][4]=s[6][4]='X';
		if(x==2) s[1][2]=s[1][3]=s[2][4]=s[3][4]=s[4][2]=s[4][3]=s[5][1]=s[6][1]=s[7][2]=s[7][3]='X';
		if(!y) s[1][7]=s[1][8]=s[2][6]=s[2][9]=s[3][6]=s[3][9]=s[5][6]=s[5][9]=s[6][6]=s[6][9]=s[7][7]=s[7][8]='X';
		if(y==1) s[2][9]=s[3][9]=s[5][9]=s[6][9]='X';
		if(y==2) s[1][7]=s[1][8]=s[2][9]=s[3][9]=s[4][7]=s[4][8]=s[5][6]=s[6][6]=s[7][7]=s[7][8]='X';
		if(y==3) s[1][7]=s[1][8]=s[2][9]=s[3][9]=s[4][7]=s[4][8]=s[5][9]=s[6][9]=s[7][7]=s[7][8]='X';
		if(y==4) s[2][6]=s[2][9]=s[3][6]=s[3][9]=s[4][7]=s[4][8]=s[5][9]=s[6][9]='X';
		if(y==5) s[1][7]=s[1][8]=s[2][6]=s[3][6]=s[4][7]=s[4][8]=s[5][9]=s[6][9]=s[7][7]=s[7][8]='X';
		if(y==6) s[1][7]=s[1][8]=s[2][6]=s[3][6]=s[4][7]=s[4][8]=s[5][6]=s[5][9]=s[6][6]=s[6][9]=s[7][7]=s[7][8]='X';
		if(y==7) s[1][7]=s[1][8]=s[2][9]=s[3][9]=s[5][9]=s[6][9]='X';
		if(y==8) s[1][7]=s[1][8]=s[2][6]=s[2][9]=s[3][6]=s[4][7]=s[4][8]=s[5][6]=s[5][9]=s[6][6]=s[6][9]=s[7][7]=s[7][8]='X';
		if(y==9) s[1][7]=s[1][8]=s[2][6]=s[2][9]=s[3][6]=s[4][7]=s[4][8]=s[5][9]=s[6][9]=s[7][7]=s[7][8]='X';
		if(!p) s[1][14]=s[1][15]=s[2][13]=s[2][16]=s[3][13]=s[3][16]=s[5][16]=s[5][13]=s[5][16]=s[6][13]=s[6][16]=s[7][14]=s[7][15]='X';
		if(p==1) s[2][16]=s[3][16]=s[5][16]=s[6][16]='X';
		if(p==2) s[1][14]=s[1][15]=s[2][16]=s[3][16]=s[4][14]=s[4][15]=s[5][13]=s[6][13]=s[7][14]=s[7][15]='X';
		if(p==3) s[1][14]=s[1][15]=s[2][16]=s[3][16]=s[4][14]=s[4][15]=s[5][16]=s[6][16]=s[7][14]=s[7][15]='X';
		if(p==4) s[2][13]=s[2][16]=s[3][13]=s[3][16]=s[4][14]=s[4][15]=s[5][16]=s[6][16]='X';
		if(p==5) s[1][14]=s[1][15]=s[2][13]=s[3][13]=s[4][14]=s[4][15]=s[5][16]=s[6][16]=s[7][14]=s[7][15]='X';
		if(!q) s[1][19]=s[1][20]=s[2][18]=s[2][21]=s[3][18]=s[3][21]=s[5][18]=s[5][21]=s[6][18]=s[6][21]=s[7][19]=s[7][20]='X';
		if(q==1) s[2][21]=s[3][21]=s[5][21]=s[6][21]='X';
		if(q==2) s[1][19]=s[1][20]=s[2][21]=s[3][21]=s[4][19]=s[4][20]=s[5][18]=s[6][18]=s[7][19]=s[7][20]='X';
		if(q==3) s[1][19]=s[1][20]=s[2][21]=s[3][21]=s[4][19]=s[4][20]=s[5][21]=s[6][21]=s[7][19]=s[7][20]='X';
		if(q==4) s[2][18]=s[2][21]=s[3][18]=s[3][21]=s[4][19]=s[4][20]=s[5][21]=s[6][21]='X';
		if(q==5) s[1][19]=s[1][20]=s[2][18]=s[3][18]=s[4][19]=s[4][20]=s[5][21]=s[6][21]=s[7][19]=s[7][20]='X';
		if(q==6) s[1][19]=s[1][20]=s[2][18]=s[3][18]=s[4][19]=s[4][20]=s[5][18]=s[5][21]=s[6][18]=s[6][21]=s[7][19]=s[7][20]='X';
		if(q==7) s[1][19]=s[1][20]=s[2][21]=s[3][21]=s[5][21]=s[6][21]='X';
		if(q==8) s[1][19]=s[1][20]=s[2][18]=s[2][21]=s[3][18]=s[3][21]=s[4][19]=s[4][20]=s[5][18]=s[5][21]=s[6][18]=s[6][21]=s[7][19]=s[7][20]='X';
		if(q==9) s[1][19]=s[1][20]=s[2][18]=s[2][21]=s[3][18]=s[3][21]=s[4][19]=s[4][20]=s[5][21]=s[6][21]=s[7][19]=s[7][20]='X';
		for(int k=1;k<=7;k++) for(int l=1;l<=21;l++) t[i][j][k][l]=s[k][l];
	}
	for(int i=0;i<24;i++) for(int j=0;j<60;j++) {
		int fg=1;
		for(int k=1;k<=7;k++) for(int l=1;l<=21;l++) d[k][l]=1;
		for(int k=1,x=i,y=j;k<=n;k++) {
			for(int p=1;p<=7;p++) for(int q=1;q<=21;q++) if(t[x][y][p][q]!=ch[k][p][q]) {
				d[p][q]=0;
				if(!a[p][q]&&!b[p][q]) fg=0;
			}
			y++;if(y==60) x++,y=0;if(x==24) x=0;
		}
		if(fg) {
			ok=1;
			for(int k=1;k<=7;k++) for(int l=1;l<=21;l++) g1[k][l]|=a[k][l],g2[k][l]|=b[k][l],g3[k][l]|=d[k][l];
		}
	}
	if(!ok) puts("impossible"),exit(0);
	for(int i=1;i<=7;i++,puts("")) for(int j=1;j<=21;j++) pc(!f[i][j]?'.':g1[i][j]+g2[i][j]+g3[i][j]>1?'?':g1[i][j]?'0':g2[i][j]?'1':'W');
}
signed main() {int T=1;while(T--) QwQ();}
```

注意以下细节：

1. 数组要开够。

1. 字符画的细节。

1. 格子不在段上要直接输出 `.`。

1. `X` 和 `W` 都是大写。

1. 小时前导零不显示。

1. 考虑有多个初始时间满足要求的情况。
