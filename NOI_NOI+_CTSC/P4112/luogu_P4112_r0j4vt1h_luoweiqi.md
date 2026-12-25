## 题面  
[P4112[HEOI2015] 最短不公共子串](https://www.luogu.com.cn/problem/P4112)
## 思路
看上去像是可以四个问题一起做的，但我不会，所以分开考虑。  
问题 1：$a$ 子串不是 $b$ 子串。  
数据这么小开个字典树，将 $b$ 的所有后缀丢进字典树中，以 $a$ 的每一位为开始，丢进字典树里，找第一个不在字典树里的位置即可。  
代码：  
```
void insert(int p) {
	int rt=1;
	for(int i=p;i<m;i++) {
		if(!tr[rt][b[i]-'a']) tr[rt][b[i]-'a']=++tot,dep[tot]=dep[rt]+1;//这个dep是解决问题3的
		rt=tr[rt][b[i]-'a'];
	}
}
int query(int p) {
	int rt=1;
	for(int i=p;i<n;i++) {
		rt=tr[rt][a[i]-'a'];
		if(!rt) return i-p+1;
	}
	return inf;
}
main:
	for(int i=0;i<m;i++) insert(i);
	for(int i=0;i<n;i++) ans1=min(ans1,query(i));
	if(ans1==inf) cout<<-1<<"\n";
	else cout<<ans1<<"\n";
```
问题 2：$a$ 子串不是 $b$ 子序列。  
考虑维护 $f_{i,j}$ 表示 $a$ 从第 $i$ 位开始，子串长度为 $j$ 的子串在 $b$ 中作为子序列出现的首位的最大值，**形象化的说至少从 $b$ 的第 $f_{i,j}$ 位开始，才能找到一个子序列与 $a$ 从第 $i$ 开始长度为 $j$ 的子串匹配**，特别的若 $b$ 的任一序列都无法匹配对应的子串，则 $f_{i,j} = 0$。  
从后往前转移，$f_{i,j}$ 即为 $b$ 序列中前 $f_{i+1,j-1}-1$ 位中 $a_i$ 最晚出现的位置。  
可以用 $lt_{i,j}$ （$b$ 前 $i$ 位中字符 $j$ 最晚出现的位置），$p_i$ （当前时刻 $b$ 中字符 $j$ 最晚出现的位置）辅助转移。  
代码：  
```
	for(int i=0;i<26;i++) p[i]=inf;
	for(int i=0;i<m;i++) {
		for(int j=0;j<26;j++) lt[i][j]=p[j];
		p[b[i]-'a']=i;
	}
	for(int j=0;j<26;j++) lt[m][j]=p[j];
	for(int i=0;i<=n+1;i++) for(int j=0;j<=n+1;j++) f[i][j]=inf;
	for(int i=n-1;i>=0;i--) {
		f[i][1]=lt[m][a[i]-'a'];
		if(f[i][1]==inf) ans2=min(ans2,1);
		for(int j=2;j<=n&&i+j-1<m;j++) {
			if(f[i+1][j-1]!=inf) f[i][j]=lt[f[i+1][j-1]][a[i]-'a'];
			if(f[i][j]==inf) ans2=min(ans2,j);
		}
	}
	if(ans2==inf) cout<<-1<<"\n";
	else cout<<ans2<<"\n";
```
问题 3：$a$ 子序列不是 $b$ 子串。  
考虑在问题 1 的基础上进行操作，由于是 $a$ 的子序列，所以每遍历到一个字符 $a_i$ 都意味着之前出现的所有子序列都可以添加一个字符 $a_i$ 形成新的子序列（废话），投影到字典树上即之前能到的每一个点都可以往 $a_i$ 的反向延伸一个子节点，暴力做是 $O(n^3)$，考虑优化。  
想一件事，如果存在 $a_j=a_i(j<i)$，且不存在 $a_k=a_i(j<k<i)$，那么在 $a_j$ 之前能到的点都已经往 $a_i$ 方向延伸过了，而在 $a_j$ 出现后能到的点一定可以往 $a_i$ 方向延伸一次，于是可以用 $p_i$ 记录之前 $a_i$ 已经延伸过的点，字典树上每一个点至多遍历 26 次，可以接受。  
代码（建树展示过了，不再展示）：  
```
	for(int i=0;i<26;i++) p[i]=1;
	top=1,st[1]=1;
	for(int i=0;i<n;i++) {
		int now=top;
		for(int &j=p[a[i]-'a'];j<=now;j++) {
			if(!tr[st[j]][a[i]-'a']) ans3=min(ans3,dep[st[j]]+1);
			else st[++top]=tr[st[j]][a[i]-'a'];
		}
	}
	if(ans3==inf) cout<<-1<<"\n";
	else cout<<ans3<<"\n";
```
问题 4：$a$ 子序列不是 $b$ 子序列。  
考虑在问题 2 的基础上做，维护 $mn_j$ 表示目前长度为 $j$ 的子序列的 $f_{i,j}$ 的最小值，显然 $f_{i,j}$ 就是 $mn_j$ 前 $a_i$ 最晚出现的位置。  
代码：  
```
	for(int i=0;i<=n+1;i++) for(int j=0;j<=n+1;j++) f[i][j]=inf;
	for(int i=0;i<=n+1;i++) mn[i]=m;
	for(int i=n-1;i>=0;i--) {
		f[i][1]=lt[m][a[i]-'a'];
		if(f[i][1]==inf) ans4=min(ans4,1);
		for(int j=2;j<=n&&i+j-1<m;j++) {
			if(mn[j-1]!=inf) f[i][j]=lt[mn[j-1]][a[i]-'a'];
			if(f[i][j]==inf) ans4=min(ans4,j);
		}
		for(int j=1;j<=n&&i+j-1<m;j++) {
			if(mn[j]==inf||f[i][j]==inf) mn[j]=inf;
			else mn[j]=min(mn[j],f[i][j]);
		}
	}
	if(ans4==inf) cout<<-1<<"\n";
	else cout<<ans4<<"\n";
```
