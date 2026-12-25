这道题我们看到的第一眼可能会觉得不太好做，因为又是拿又是放的，钥匙种类还十分多，不太好记录处理。

不过我们首先考虑如果可以从初状态到达末状态，那么显然把所有需要拿钥匙都先拿到手里，然后再去放钥匙一定是不劣的,甚至是一件非常好的事情。

所以我们首先做 bfs，记录所有可以到达的位置。

但是这里有一个比较难做的事情，就是有些点第一次到达的时候可能手上没有钥匙，但是后来拿到钥匙的时候就可以去往这个点了，然而我们不可能记录手上有那些钥匙的，原因上面说过了，钥匙种类太多，不可能进行状压之类的操作的，所以我们可以使用另外一种方法：开若干个队列，如果 $v$ 是当前只要拿到对应钥匙就可以访问的点，那我们就把 $v$ 放进编号为 $C_v$ 的队列中，那么之后当我们获得一把颜色为 $Col$ 的钥匙的时候，只需要访问处于编号为 $Col$ 的队列中的点，将它们拓展进 bfs 的队列中即可。

```c++
q.push(1);
vis1[1]=1;
while(!q.empty()){
    int u=q.front(),idx=S[u];
    q.pop();
    has[idx]=1;
    while(!wait[idx].empty()){
        int x=wait[idx].front();
        wait[idx].pop();
        if(vis1[x])continue;
        vis1[x]=1;
        q.push(x);
    }
    for(int v:e[u]){
        if(vis1[v])continue;
        if(has[C[v]]||v==1){
            vis1[v]=1;
            q.push(v);
        }else if(!inwait[v]){
            inwait[v]=1;
            wait[C[v]].push(v);
        }
    }
}
```

注意到图可能不联通，那么如果一个点 $u$ 在这一次 bfs 中无法访问，如果想要合法，那么 $S_u$ 一定要等于 $F_u$，因为我们无法更改 $u$ 这个房间中的钥匙。

然后我们考虑怎么放钥匙呢？我们不可能模拟放钥匙的过程，但是不妨把这个问题倒过来做，也就是将 $S_u$ 换成 $F_u$，然后重新做一次 bfs，为什么这么做可以呢？

我们可以直接想怎么构造解，由于第一次 bfs 时我们已经把所有需要的钥匙都拿到手上了，所以我们每走一步拿起 $F_u$，相当于我们在构造时这个位置放 $F_u$，从 $u$ 走到 $v$，就相当于从 $v$ 走到 $u$，也就是将所有操作倒置，得到的一条路线就是合法的。

但是这里有一个要注意的点，如果这个位置在第一次 bfs 中没有访问，那么在第二次 bfs 中也不能访问。

然后再判断是否有解，如果一个点在第一次 bfs 中被访问了，那么在第二次 bfs 中一定要被访问，和上一条放在一起，也就是第一次 bfs 和第二次 bfs 的访问情况一定是相同的，不然就是非法的。

## Code

```c++
/*by qwer6*/
/*略去缺省源和快读快写*/
const int N=1e5+5;
int n,m;
int C[N],S[N],F[N];
bool vis1[N],vis2[N],has[N],inwait[N];
vector<int>e[N];
queue<int>q,wait[N];
void clearwait(){
	for(int i=1;i<=100000;i++)
		while(!wait[i].empty())
			wait[i].pop();
}
void init(){
	memset(has,0,sizeof(has));
	clearwait();
	for(int i=1;i<=n;i++){
		e[i].clear();
		vis1[i]=vis2[i]=inwait[i]=0;
	}
}
bool check1(){
	for(int i=1;i<=n;i++){
		if(vis1[i])continue;
		if(S[i]!=F[i])return false;
	}
	return true;
}
bool check2(){
	for(int i=1;i<=n;i++)
		if(vis1[i]&&!vis2[i])return false;
	return true;
}
signed main(){
	int t;
	read(t);
	while(t--){
		read(n),read(m);
		init();
		for(int i=1;i<=n;i++)read(C[i]);
		for(int i=1;i<=n;i++)read(S[i]);
		for(int i=1;i<=n;i++)read(F[i]);
		for(int i=1,u,v;i<=m;i++){
			read(u),read(v);
			e[u].push_back(v);
			e[v].push_back(u);
		}
		q.push(1);
		vis1[1]=1;
		while(!q.empty()){
			int u=q.front(),idx=S[u];
			q.pop();
			has[idx]=1;
			while(!wait[idx].empty()){
				int x=wait[idx].front();
				wait[idx].pop();
				if(vis1[x])continue;
				vis1[x]=1;
				q.push(x);
			}
			for(int v:e[u]){
				if(vis1[v])continue;
				if(has[C[v]]||v==1){
					vis1[v]=1;
					q.push(v);
				}else if(!inwait[v]){
					inwait[v]=1;
					wait[C[v]].push(v);
				}
			}
		}
		if(!check1()){
			puts("NO");
			continue;
		}
		for(int i=1;i<=n;i++){
			if(vis1[i])has[S[i]]=0;
			inwait[i]=0;
		}
		clearwait();
		q.push(1);
		vis2[1]=1;
		while(!q.empty()){
			int u=q.front(),idx=F[u];
			q.pop();
			has[idx]=1;
			while(!wait[idx].empty()){
				int x=wait[idx].front();
				wait[idx].pop();
				if(vis2[x])continue;
				vis2[x]=1;
				q.push(x);
			}
			for(int v:e[u]){
				if(!vis1[v])continue;
				if(vis2[v])continue;
				if(has[C[v]]||v==1||C[v]==F[v]){
					vis2[v]=1;
					q.push(v);
				}else if(!inwait[v]){
					inwait[v]=1;
					wait[C[v]].push(v);
				}
			}
		}
		puts(check2()?"YES":"NO");
	}
}
```
