import 'dart:async';
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import 'package:flutter_animate/flutter_animate.dart';
import 'package:google_fonts/google_fonts.dart';
import 'package:share_plus/share_plus.dart';

const navy = Color(0xFF0A0E17), panel = Color(0xFF141B2B);
const gold = Color(0xFFFFD700), cyan = Color(0xFF00E5FF);
final isFa = ValueNotifier<bool>(true);

class T {
  final String fa, en;
  const T(this.fa, this.en);
  String get s => isFa.value ? fa : en;
}

class Hadith {
  final String ar;
  final T tr, src;
  const Hadith(this.ar, this.tr, this.src);
}

class Choice {
  final T text, reply;
  final bool ok;
  const Choice(this.text, this.reply, {this.ok = false});
}

class Stage {
  final T npc;
  final List<Choice> choices;
  final Hadith card;
  const Stage(this.npc, this.choices, this.card);
}

const stages = [
  Stage(
    T('ساعت ۳ بامداده. اگه خدا عادله، چرا دنیا این‌قدر درد داره؟ پس حتماً عدلی در کار نیست.',
        'It is 3 AM. If God is just, why is there so much pain? So there is no justice.'),
    [
      Choice(T('راست میگی، بیا با هم ناامید شیم.', 'True, let us despair together.'),
          T('همدلی عالیه، ولی غرق شدنِ دونفره اسمش نجات‌غریق نیست!', 'Nice empathy, but two people drowning is not a rescue!')),
      Choice(T('«نمی‌دونم حکمتش چیه» با «حکمتی نداره» فرق داره.', '"I do not know the reason" is not "there is none".'),
          T('آفرین! ندیدنِ دلیل، دلیلِ نبودنش نیست.', 'Yes! Not seeing a reason does not prove there is none.'), ok: true),
      Choice(T('قهوه نخور، درست میشه.', 'Skip the coffee, it will pass.'),
          T('مغالطهٔ طفره! سؤالش جدیه، حتی ساعت ۳.', 'Dodging! The question is serious, even at 3.')),
    ],
    Hadith('وَأَمَّا الْعَدْلُ فَأَنْ لَا تَنْسُبَ إِلَى خَالِقِكَ مَا لَامَكَ عَلَيْهِ',
        T('امام صادق(ع): عدل این است که کاری را که خدا تو را بر آن سرزنش کرده، به آفریدگارت نسبت ندهی.',
            'Imam al-Sadiq: Justice means not attributing to your Creator what He blames you for.'),
        T('شیخ صدوق، التوحید، باب معنی التوحید و العدل، ح۱', 'al-Saduq, al-Tawhid, ch. on Tawhid and Justice, h.1')),
  ),
  Stage(
    T('باشه. ولی ظلمِ آدم‌ها چی؟ یا خدا مجبورشون کرده، یا ولشون کرده.',
        'Fine. But human cruelty? God either forces them or has abandoned them.'),
    [
      Choice(T('همه‌چی جبره؛ کسی مقصر نیست.', 'All is fate; nobody is to blame.'),
          T('پس چرا دیشب از دست همسایه‌ات شاکی بودی؟', 'Then why were you mad at your neighbour last night?')),
      Choice(T('خدا رفته مرخصی، همه‌چی دست ماست.', 'God is on leave; it is all on us.'),
          T('موجودِ وابسته، قدرتِ کاملاً مستقل؟ نچ.', 'A dependent being with fully independent power? Nope.')),
      Choice(T('راه سومی هست: انتخاب واقعیه، ولی قدرتش از خداست.', 'A third way: the choice is real, the power is God-given.'),
          T('دوگانهٔ کاذب ترکید! اختیار یعنی مسئولیت.', 'False dilemma popped! Choice means responsibility.'), ok: true),
    ],
    Hadith('لَا جَبْرَ وَلَا تَفْوِيضَ وَلَكِنْ أَمْرٌ بَيْنَ أَمْرَيْنِ',
        T('امام صادق(ع): نه جبر است و نه واگذاریِ مطلق؛ بلکه امری میان این دو.',
            'Imam al-Sadiq: Neither compulsion nor total delegation, but a matter between the two.'),
        T('کلینی، الکافی، ج۱، باب الجبر و القدر و الأمر بین الأمرین', 'al-Kulayni, al-Kafi, vol.1, ch. on Compulsion and Destiny')),
  ),
  Stage(
    T('آخرش: چرا آدمِ خوب بیشتر زمین می‌خوره؟ من که سعی کردم خوب باشم.',
        'Last one: why do good people suffer more? I tried to be good.'),
    [
      Choice(T('بلا همیشه مجازاته؛ حتماً گندی زدی.', 'Suffering is always punishment; you messed up.'),
          T('هی! با این منطق، پیامبرها باید بدترین‌ها باشن.', 'Hey! By that logic prophets would be the worst.')),
      Choice(T('سختی می‌تونه میدانِ رشد و پاک‌شدن باشه، نه لزوماً طرد.', 'Hardship can be growth and purification, not rejection.'),
          T('دقیقاً. وزنهٔ سنگین‌تر، عضلهٔ قوی‌تر؛ البته کمک‌خواستن هم مجازه.', 'Exactly. Heavier weight, stronger muscle; asking for help is allowed.'), ok: true),
      Choice(T('درد اصلاً وجود نداره.', 'Pain does not exist.'),
          T('اینو به انگشت کوچیکهٔ پات و پایهٔ مبل بگو.', 'Tell that to your little toe and the sofa leg.')),
    ],
    Hadith('إِنَّمَا الْمُؤْمِنُ بِمَنْزِلَةِ كِفَّةِ الْمِيزَانِ، كُلَّمَا زِيدَ فِي إِيمَانِهِ زِيدَ فِي بَلَائِهِ',
        T('امام صادق(ع): مؤمن همچون کفهٔ ترازوست؛ هرچه بر ایمانش افزوده شود، بر بلایش نیز افزوده می‌شود.',
            'Imam al-Sadiq: The believer is like a pan of a scale: as faith increases, so does trial.'),
        T('کلینی، الکافی، ج۲، باب شدة ابتلاء المؤمن، ح۱۰', 'al-Kulayni, al-Kafi, vol.2, Severity of the Believer’s Trial, h.10')),
  ),
];

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({super.key});
  @override
  Widget build(BuildContext context) => ValueListenableBuilder<bool>(
        valueListenable: isFa,
        builder: (_, fa, __) {
          final base = ThemeData(brightness: Brightness.dark, useMaterial3: true,
              scaffoldBackgroundColor: navy,
              colorScheme: const ColorScheme.dark(primary: cyan, secondary: gold, surface: panel));
          return MaterialApp(
            debugShowCheckedModeBanner: false,
            theme: base.copyWith(textTheme: GoogleFonts.vazirmatnTextTheme(base.textTheme)),
            builder: (_, child) => Directionality(
                textDirection: fa ? TextDirection.rtl : TextDirection.ltr, child: child!),
            home: const Splash(),
          );
        },
      );
}

class Splash extends StatefulWidget {
  const Splash({super.key});
  @override
  State<Splash> createState() => _SplashState();
}

class _SplashState extends State<Splash> {
  Timer? timer;
  @override
  void initState() {
    super.initState();
    timer = Timer(const Duration(seconds: 2), () {
      if (mounted) Navigator.pushReplacement(context, MaterialPageRoute(builder: (_) => const Cases()));
    });
  }

  @override
  void dispose() {
    timer?.cancel();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) => Scaffold(
        body: Center(
          child: Column(mainAxisSize: MainAxisSize.min, children: [
            const Icon(Icons.fingerprint, size: 110, color: cyan).animate().scale(duration: 700.ms),
            const SizedBox(height: 16),
            Text(const T('کارآگاه پارادوکس', 'Paradox Detective').s,
                    style: const TextStyle(fontSize: 30, color: gold, fontWeight: FontWeight.bold))
                .animate().fadeIn(delay: 500.ms).shimmer(delay: 900.ms),
          ]),
        ),
      );
}

class Cases extends StatelessWidget {
  const Cases({super.key});
  void open(BuildContext c, Widget w) => Navigator.push(c, MaterialPageRoute(builder: (_) => w));

  @override
  Widget build(BuildContext context) => ValueListenableBuilder<bool>(
        valueListenable: isFa,
        builder: (_, fa, __) => Scaffold(
          appBar: AppBar(title: Text(const T('پرونده‌های ذهن', 'Mind Files').s), backgroundColor: navy),
          drawer: Drawer(
            child: ListView(children: [
              const SizedBox(height: 24),
              SwitchListTile(title: const Text('English'), value: !fa, onChanged: (v) => isFa.value = !v),
              ListTile(
                  leading: const Icon(Icons.info_outline, color: gold),
                  title: Text(const T('درباره ما', 'About Us').s),
                  onTap: () => open(context, const About())),
            ]),
          ),
          body: ListView(padding: const EdgeInsets.all(20), children: [
            box(
              cyan,
              ListTile(
                leading: const Icon(Icons.nightlight_round, color: cyan, size: 34),
                title: Text(const T('معمای ساعت ۳ بامداد و دنیای بی‌نظم', 'The 3 AM Void').s),
                subtitle: Text(const T('اگر خدا عادل و مهربان است، رنج چرا؟', 'If God is just and merciful, why suffering?').s),
                onTap: () => open(context, const Game()),
              ),
            ),
            box(
              Colors.white24,
              ListTile(
                enabled: false,
                leading: const Icon(Icons.lock_outline),
                title: Text(const T('توهم جبر', 'The Illusion of Determinism').s),
                subtitle: Text(const T('به‌زودی', 'Coming soon').s),
              ),
            ),
          ]),
        ),
      );
}

Widget box(Color border, Widget child) => Container(
      margin: const EdgeInsets.symmetric(vertical: 8),
      padding: const EdgeInsets.all(8),
      decoration: BoxDecoration(
          color: panel, borderRadius: BorderRadius.circular(18), border: Border.all(color: border)),
      child: Material(color: Colors.transparent, child: child),
    );

class Msg {
  final T text;
  final int who; // 0 client, 1 Baseer, 2 detective
  const Msg(this.text, this.who);
}

class Game extends StatefulWidget {
  const Game({super.key});
  @override
  State<Game> createState() => _GameState();
}

class _GameState extends State<Game> {
  int stage = 0, score = 40;
  bool busy = false, done = false;
  final scroll = ScrollController();
  final log = <Msg>[Msg(stages[0].npc, 0)];

  @override
  void dispose() {
    scroll.dispose();
    super.dispose();
  }

  void down() => WidgetsBinding.instance.addPostFrameCallback((_) {
        if (scroll.hasClients) {
          scroll.animateTo(scroll.position.maxScrollExtent, duration: 300.ms, curve: Curves.easeOut);
        }
      });

  Future<void> pick(Choice c) async {
    if (busy) return;
    setState(() {
      busy = true;
      log.add(Msg(c.text, 2));
      log.add(Msg(c.reply, 1));
      score = (score + (c.ok ? 20 : -5)).clamp(0, 100);
    });
    down();
    if (c.ok) {
      HapticFeedback.mediumImpact();
      await Future.delayed(900.ms);
      if (!mounted) return;
      await showCard(context, stages[stage].card);
      if (!mounted) return;
      setState(() {
        if (stage < stages.length - 1) {
          stage++;
          log.add(Msg(stages[stage].npc, 0));
        } else {
          done = true;
          log.add(const Msg(T('هنوز درد دارم، ولی دیگه فکر نمی‌کنم تنها و بی‌معنیه.',
              'It still hurts, but I no longer think it is meaningless or that I am alone.'), 0));
        }
      });
      down();
    }
    setState(() => busy = false);
  }

  @override
  Widget build(BuildContext context) {
    final level = score >= 80
        ? const T('بصیرت', 'Insight')
        : score >= 55 ? const T('در مسیر', 'On the way') : const T('تردید', 'Doubt');
    return Scaffold(
      appBar: AppBar(backgroundColor: navy, title: Text('${const T('سنج یقین', 'Yaqeen').s}: $score (${level.s})')),
      body: SafeArea(
        child: Column(children: [
          LinearProgressIndicator(value: score / 100, color: gold, backgroundColor: panel),
          Expanded(
            child: ListView.builder(
              controller: scroll,
              padding: const EdgeInsets.all(12),
              itemCount: log.length,
              itemBuilder: (_, i) {
                final m = log[i];
                final name = [const T('نیما', 'Nima'), const T('بصیر', 'Baseer'), const T('کارآگاه', 'Detective')][m.who];
                final color = [Colors.white38, gold, cyan][m.who];
                return Align(
                  key: ValueKey(i),
                  alignment: m.who == 2 ? AlignmentDirectional.centerEnd : AlignmentDirectional.centerStart,
                  child: FractionallySizedBox(
                    widthFactor: .86,
                    child: box(
                      color,
                      Padding(
                        padding: const EdgeInsets.all(8),
                        child: Column(crossAxisAlignment: CrossAxisAlignment.start, children: [
                          Text(name.s, style: TextStyle(color: color, fontWeight: FontWeight.bold)),
                          Text(m.text.s, style: const TextStyle(height: 1.7)),
                        ]),
                      ),
                    ),
                  ),
                ).animate().fadeIn().slideY(begin: .15);
              },
            ),
          ),
          Padding(
            padding: const EdgeInsets.all(12),
            child: done
                ? FilledButton(
                    onPressed: () => Navigator.pop(context),
                    child: Text(const T('پرونده حل شد؛ بازگشت', 'Case closed; go back').s))
                : Column(crossAxisAlignment: CrossAxisAlignment.stretch, children: [
                    for (final c in stages[stage].choices)
                      Padding(
                        padding: const EdgeInsets.only(top: 6),
                        child: OutlinedButton(
                            onPressed: busy ? null : () => pick(c),
                            child: Text(c.text.s, textAlign: TextAlign.center)),
                      ),
                  ]),
          ),
        ]),
      ),
    );
  }
}

Future<void> showCard(BuildContext context, Hadith h) => showDialog(
      context: context,
      barrierDismissible: false,
      builder: (ctx) => Dialog(
        backgroundColor: panel,
        shape: RoundedRectangleBorder(
            borderRadius: BorderRadius.circular(24), side: const BorderSide(color: gold, width: 2)),
        child: SingleChildScrollView(
          padding: const EdgeInsets.all(22),
          child: Column(mainAxisSize: MainAxisSize.min, children: [
            const Icon(Icons.auto_awesome, color: gold, size: 36),
            const SizedBox(height: 14),
            Text(h.ar,
                textDirection: TextDirection.rtl,
                textAlign: TextAlign.center,
                style: GoogleFonts.amiri(fontSize: 26, height: 2, color: gold)),
            const Divider(color: cyan),
            Text(h.tr.s, textAlign: TextAlign.center, style: const TextStyle(height: 1.8)),
            const SizedBox(height: 10),
            Text(h.src.s, textAlign: TextAlign.center, style: const TextStyle(color: cyan, fontSize: 12)),
            const SizedBox(height: 16),
            Wrap(spacing: 12, children: [
              OutlinedButton.icon(
                  icon: const Icon(Icons.share),
                  label: Text(const T('اشتراک', 'Share').s),
                  onPressed: () => Share.share('${h.ar}\n\n${h.tr.s}\n${h.src.s}\n@ibn_abi_alsalt')),
              FilledButton(onPressed: () => Navigator.pop(ctx), child: Text(const T('ادامه', 'Continue').s)),
            ]),
          ]),
        ),
      ).animate().fadeIn().scale(begin: const Offset(.85, .85)).shimmer(delay: 400.ms, color: gold),
    );

class About extends StatelessWidget {
  const About({super.key});
  @override
  Widget build(BuildContext context) => Scaffold(
        appBar: AppBar(title: Text(const T('درباره ما', 'About Us').s), backgroundColor: navy),
        body: Center(
          child: Padding(
            padding: const EdgeInsets.all(24),
            child: box(
              gold,
              Padding(
                padding: const EdgeInsets.all(20),
                child: Column(mainAxisSize: MainAxisSize.min, children: [
                  const Text('پروژه پارادوکس: بازخوانی عقلانی احادیث اهل‌بیت (ع)',
                      textAlign: TextAlign.center, style: TextStyle(fontSize: 20, color: gold)),
                  const SizedBox(height: 18),
                  Text(const T('سازنده: ابن ابی الصلت', 'Creator: ابن ابی الصلت').s),
                  const SelectableText('Instagram: @ibn_abi_alsalt', style: TextStyle(color: cyan)),
                  const Text('Version 1.0.0'),
                ]),
              ),
            ),
          ),
        ),
      );
}
