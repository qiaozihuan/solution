### 思路

我们发现这题数据很小，首先想到的就是状压DP，再看这是和二维图有关，结合题意经过长时间的头脑风暴就能想到轮廓线DP。

轮廓线可以这样分类：

- 当行数是第一行时，轮廓线就是左边的元素
- 当行数大于第一行时，轮廓线就是左边加上上边到最左边一行

经过分析我们可以发现轮廓线里面最多出现 $5$ 个不同连通块，那我们就用6进制来状态压缩。

现在其实就可以给出状态定义了：

- `cnt` 代表用了多少块空地
- `state` 代表状态压缩的数字
- `close` 代表当前状态上有几个已经闭合，后续绝对不可能再连通的区块

设$n_1$代表当前  `state`  选择建造之后状压数，$n_2$代表当前  `state`  选择不建造之后状压数， `newclose`  代表当前新状态有几个已经闭合的连通块，我们发现无论满不满足建造条件都可以选择不建造。

那么递推转移就可以写成

- 不建造：$dp[next][cnt][n_2][newclose]+=dp[cur][cnt][state][close]$
- 建造：$dp[next][cnt+1][n_1][close]+=dp[cur][cnt][state][close]$

### 优化

我们发现如果传统的写`dp`数组的话我们会发现其 `state` 最大有 $6^{8}$ 就是 $1679616$ 这么大的数据，考虑到还有 `cnt` 和 `close` 其**大小**非常**恐怖**，我们仔细分析一下，可以发现其实所有的当前状态都是由先前的满足条件的状态衍生而来，换句话说我们只需要保留满足条件的状态然后再在其基础上进行递推即可，满不满足条件就看 `close` 和 $2$ 的关系和 `cnt` 和 `k` 的关系。

这里就用到哈希滚动，我们把当前的状态作为 `Key`，把几种可能看作 `Value` 即可。

**此外**，对于一个状态压缩数我们还要先进行标准化，比如 $[4, 0, 5, 0, 0, 3]$ 我们要变成 $[1,0,2,0,0,3]$ ，含义上并无区别，只是为了防止数据过于复杂时连通块编号超过  $5$ 导致混淆出错。
核心思路就这些

我的代码是用java写的，有些冗长，个人习惯原因，见谅

AC代码：

```java
import java.util.*;
import java.io.*;
public class Main {
	static int N,K;
	static char map[][];
	static HashMap<Key, Long> cur = new HashMap();
	static HashMap<Key, Long> next = new HashMap();
	static class Key{
		int cnt, state, close;
		public Key(int c, int s, int cl){
			cnt = c; state = s; close = cl;
		}
		@Override
        public boolean equals(Object obj) {
            if (this == obj) return true;
            if (!(obj instanceof Key)) return false;

            Key other = (Key) obj;
            return cnt == other.cnt
                    && state == other.state
                    && close == other.close;
		}
        @Override
        public int hashCode() {
            return Objects.hash(cnt, state, close);
        }
	}
	static Integer[] std(Integer s[]) {
		int change[] = new int[6];
		int nextId = 1;
		for(int index = 0; index < N; index++) {
			if(s[index] == 0) continue;
			int old = s[index];
			if(change[old] == 0) change[old] = nextId++;
			s[index] = change[old];
		}
		return s;
	}
	static int getnum(Integer s[]) {
		int ns = 0, pow = 1;
		for(int index = 0; index < N; index++) {
			ns += s[index] * pow;
			pow *= 6;
		}
		return ns;
	}
	public static void solve()throws Exception {
		N = nextInt(); K = nextInt();
		map = new char[N][N];
		for(int i = 0; i < N; i++) {
			String s = next();
			for(int j = 0; j < N; j++) map[i][j] = s.charAt(j);
		}
		cur.put(new Key(0, 0, 0), 1L);
		for(int i = 0; i < N; i++) {
			for(int j = 0; j < N; j++) {
				next.clear();
				for(Map.Entry<Key, Long> entry : cur.entrySet()) {
					Key key = entry.getKey();
					long ways = entry.getValue();
					Integer put[];
					//不建造
					Integer s[] = new Integer[N];
					int temp = key.state;
					for(int index = 0; index < N; index++) {
						s[index] = temp % 6;
						temp /= 6;
					}
					put = s.clone();
					int oldup = s[j];
					s[j] = 0;
					int ns = 0;
					int newclose = key.close;
					if(oldup != 0 && !Arrays.asList(s).contains(oldup)) newclose++;
					if(newclose<=2) {
						s = std(s);
						ns = getnum(s);
						next.merge(new Key(key.cnt, ns, newclose), ways, Long::sum);
					}
					//建造
					if(map[i][j]=='.' && key.cnt < K) {
						int left = (j == 0) ? 0 : put[j-1];
						int up = put[j];
						if(left == 0 && up == 0) {
							int nid = 1;
							for(int x : put) nid = Math.max(nid, x+1);
							put[j] = nid;
						}else if(left!=0 && up==0) {
							put[j] = left;
						}else if(left==0 && up!=0) {
							put[j] = up;
						}else {
							put[j] = up;
							if(left!=up) {
								for(int index = 0; index < N; index++) {
									if(put[index] == left) put[index] = up;
								}
							}
						}
						put = std(put);
						ns = getnum(put);
						next.merge(new Key(key.cnt+1, ns, key.close), ways, Long::sum);
					}
				}
				HashMap<Key, Long> tempMap = cur;
		        cur = next;
		        next = tempMap;
			}
		}
		long ans = 0;
		for(Map.Entry<Key, Long> entry : cur.entrySet()) {
			Key key = entry.getKey();
			if(key.cnt != K) continue;
			int temp = key.state;
			boolean num[] = new boolean[6];
			int cl = 0;
			for(int i = 0 ;i < N; i++) {
				int id = temp%6;
				temp /= 6;
				if(id!=0&&!num[id]) {
					num[id] = true;
					cl++;
				}
			}
			if(key.close+cl==2) {
				ans+=entry.getValue();
			}
		}
		System.out.println(ans);
	}
	public static void main(String[] args){
		new Thread(null, Main::run, "solve", 1L<<26).start();
	}
	static StreamTokenizer in = new StreamTokenizer(
			new BufferedReader(new InputStreamReader(System.in))
	);
	static int nextInt() throws IOException	{
		in.nextToken();
		return (int) in.nval;
	}
	static String next() throws IOException {
		in.ordinaryChar('.');
	    in.ordinaryChar('#');
	    in.wordChars('.', '.');
	    in.wordChars('#', '#');
		in.nextToken();
		return in.sval;
	}
	static void run() {
		try {
			solve();
		}catch(Exception e) {
			throw new RuntimeException(e);
		}
	}
}
```
