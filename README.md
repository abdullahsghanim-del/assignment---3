# assignment---3
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';

void main() {
  runApp(const Assignment3App());
}

// ============================================================================
// 1. Shared State Model (ChangeNotifier) - No UI-only values stored here
// ============================================================================
class CourseItem {
  final String id;
  final String title;
  final String code;
  final String summary;

  const CourseItem({
    required this.id,
    required this.title,
    required this.code,
    required this.summary,
  });
}

class SharedCatalogNotifier extends ChangeNotifier {
  final List<CourseItem> _items = [
    const CourseItem(
      id: '1',
      title: 'Themes & Custom Fonts',
      code: 'A1-A2',
      summary: 'Style screens with ColorScheme.fromSeed and TextTheme across light and dark modes.',
    ),
    const CourseItem(
      id: '2',
      title: 'Forms & Input Validation',
      code: 'A2-FORM',
      summary: 'Use Form, GlobalKey<FormState>, autovalidate after failed submit, and gesture actions.',
    ),
    const CourseItem(
      id: '3',
      title: 'Stack Navigation & Tabs',
      code: 'A3-NAV',
      summary: 'Use Navigator.push, Navigator.pop, DefaultTabController, data passing, and result return.',
    ),
    const CourseItem(
      id: '4',
      title: 'Shared State Management',
      code: 'A3-STATE',
      summary: 'Share favourites and live counter across screens using ChangeNotifier and ListenableBuilder.',
    ),
  ];

  final Set<String> _favouriteIds = {'1'};

  List<CourseItem> get items => List.unmodifiable(_items);

  List<CourseItem> get favouriteItems =>
      _items.where((item) => _favouriteIds.contains(item.id)).toList();

  int get favouritesCount => _favouriteIds.length;

  bool isFavourite(String id) => _favouriteIds.contains(id);

  void toggleFavourite(String id) {
    if (_favouriteIds.contains(id)) {
      _favouriteIds.remove(id);
    } else {
      _favouriteIds.add(id);
    }
    notifyListeners();
  }

  void deleteItem(String id) {
    _items.removeWhere((item) => item.id == id);
    _favouriteIds.remove(id);
    notifyListeners();
  }
}

// ============================================================================
// 2. Light / Dark Themes & Root App
// ============================================================================
class AppTheme {
  static const Color _seedColor = Color(0xFF1565C0);

  static ThemeData buildTheme(Brightness brightness) {
    final colorScheme = ColorScheme.fromSeed(
      seedColor: _seedColor,
      brightness: brightness,
    );
    final textTheme = ThemeData(brightness: brightness).textTheme.apply(
      bodyColor: colorScheme.onSurface,
      displayColor: colorScheme.onSurface,
    );

    return ThemeData(
      useMaterial3: true,
      colorScheme: colorScheme,
      textTheme: textTheme,
      appBarTheme: AppBarTheme(
        backgroundColor: colorScheme.primaryContainer,
        foregroundColor: colorScheme.onPrimaryContainer,
      ),
      filledButtonTheme: FilledButtonThemeData(
        style: FilledButton.styleFrom(
          padding: const EdgeInsets.symmetric(horizontal: 18, vertical: 12),
        ),
      ),
      outlinedButtonTheme: OutlinedButtonThemeData(
        style: OutlinedButton.styleFrom(
          padding: const EdgeInsets.symmetric(horizontal: 18, vertical: 12),
        ),
      ),
    );
  }
}

class Assignment3App extends StatefulWidget {
  const Assignment3App({super.key});

  @override
  State<Assignment3App> createState() => _Assignment3AppState();
}

class _Assignment3AppState extends State<Assignment3App> {
  final SharedCatalogNotifier _catalogNotifier = SharedCatalogNotifier();
  ThemeMode _themeMode = ThemeMode.system;

  @override
  void dispose() {
    _catalogNotifier.dispose();
    super.dispose();
  }

  void _toggleTheme(BuildContext context) {
    final isDark = Theme.of(context).brightness == Brightness.dark;
    setState(() {
      _themeMode = isDark ? ThemeMode.light : ThemeMode.dark;
    });
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Assignment 3 - Navigation & State',
      debugShowCheckedModeBanner: false,
      theme: AppTheme.buildTheme(Brightness.light),
      darkTheme: AppTheme.buildTheme(Brightness.dark),
      themeMode: _themeMode,
      routes: {'/about-nav': (context) => const ExtraNavInfoScreen()},
      home: Builder(
        builder: (context) {
          final isDark = Theme.of(context).brightness == Brightness.dark;
          return HomeHubScreen(
            catalog: _catalogNotifier,
            isDark: isDark,
            onToggleTheme: () => _toggleTheme(context),
          );
        },
      ),
    );
  }
}

// ============================================================================
// 3. Standalone AppDrawer (Shown on every top-level screen)
// ============================================================================
class AppDrawer extends StatelessWidget {
  final SharedCatalogNotifier catalog;
  final bool isDark;
  final VoidCallback onToggleTheme;
  final String currentRouteTag;

  const AppDrawer({
    super.key,
    required this.catalog,
    required this.isDark,
    required this.onToggleTheme,
    required this.currentRouteTag,
  });

  void _openScreen(BuildContext context, String targetTag, Widget page) {
    Navigator.pop(context);
    if (currentRouteTag == targetTag) return;
    Navigator.pushReplacement(context, MaterialPageRoute(builder: (_) => page));
  }

  @override
  Widget build(BuildContext context) {
    final colorScheme = Theme.of(context).colorScheme;
    final textTheme = Theme.of(context).textTheme;

    return Drawer(
      child: ListView(
        padding: EdgeInsets.zero,
        children: [
          DrawerHeader(
            decoration: BoxDecoration(color: colorScheme.primaryContainer),
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              mainAxisAlignment: MainAxisAlignment.end,
              children: [
                Text(
                  'Assignment 3',
                  style: textTheme.headlineSmall?.copyWith(
                    color: colorScheme.onPrimaryContainer,
                    fontWeight: FontWeight.bold,
                  ),
                ),
                const SizedBox(height: 4),
                Text(
                  'Navigation & Shared State',
                  style: textTheme.bodyMedium?.copyWith(
                    color: colorScheme.onPrimaryContainer,
                  ),
                ),
              ],
            ),
          ),
          ListTile(
            leading: const Icon(Icons.home),
            title: const Text('Home & Tabs'),
            selected: currentRouteTag == 'home',
            onTap: () => _openScreen(
              context,
              'home',
              HomeHubScreen(
                catalog: catalog,
                isDark: isDark,
                onToggleTheme: onToggleTheme,
              ),
            ),
          ),
          ListTile(
            leading: const Icon(Icons.palette),
            title: const Text('A1 Screen (Themes)'),
            selected: currentRouteTag == 'a1',
            onTap: () => _openScreen(
              context,
              'a1',
              A1Screen(
                catalog: catalog,
                isDark: isDark,
                onToggleTheme: onToggleTheme,
              ),
            ),
          ),
          ListTile(
            leading: const Icon(Icons.app_registration),
            title: const Text('A2 Screen (Form)'),
            selected: currentRouteTag == 'a2',
            onTap: () => _openScreen(
              context,
              'a2',
              A2RegistrationScreen(
                catalog: catalog,
                isDark: isDark,
                onToggleTheme: onToggleTheme,
              ),
            ),
          ),
          ListTile(
            leading: const Icon(Icons.info_outline),
            title: const Text('Extra Named Route'),
            onTap: () {
              Navigator.pop(context);
              Navigator.pushNamed(context, '/about-nav');
            },
          ),
        ],
      ),
    );
  }
}

// ============================================================================
// 4. Home Screen with 3 Tabs (DefaultTabController + TabBar + TabBarView)
// ============================================================================
class HomeHubScreen extends StatelessWidget {
  final SharedCatalogNotifier catalog;
  final bool isDark;
  final VoidCallback onToggleTheme;

  const HomeHubScreen({
    super.key,
    required this.catalog,
    required this.isDark,
    required this.onToggleTheme,
  });

  @override
  Widget build(BuildContext context) {
    final colorScheme = Theme.of(context).colorScheme;
    final textTheme = Theme.of(context).textTheme;

    return DefaultTabController(
      length: 3,
      child: Scaffold(
        appBar: AppBar(
          title: const Text('Home Hub (A3)'),
          actions: [
            ListenableBuilder(
              listenable: catalog,
              builder: (context, _) {
                return Padding(
                  padding: const EdgeInsets.symmetric(horizontal: 8),
                  child: Chip(
                    avatar: Icon(
                      Icons.favorite,
                      size: 18,
                      color: colorScheme.primary,
                    ),
                    label: Text('${catalog.favouritesCount}'),
                  ),
                );
              },
            ),
            IconButton(
              tooltip: 'Toggle theme',
              onPressed: onToggleTheme,
              icon: Icon(isDark ? Icons.light_mode : Icons.dark_mode),
            ),
          ],
          bottom: const TabBar(
            tabs: [
              Tab(icon: Icon(Icons.view_list), text: 'Items'),
              Tab(icon: Icon(Icons.favorite), text: 'Favourites'),
              Tab(icon: Icon(Icons.dashboard), text: 'A1 & A2'),
            ],
          ),
        ),
        drawer: AppDrawer(
          catalog: catalog,
          isDark: isDark,
          onToggleTheme: onToggleTheme,
          currentRouteTag: 'home',
        ),
        body: TabBarView(
          children: [
            _ItemsTab(catalog: catalog),
            _FavouritesTab(catalog: catalog),
            _PreviousScreensTab(
              catalog: catalog,
              isDark: isDark,
              onToggleTheme: onToggleTheme,
              textTheme: textTheme,
              colorScheme: colorScheme,
            ),
          ],
        ),
      ),
    );
  }
}

class _ItemsTab extends StatelessWidget {
  final SharedCatalogNotifier catalog;

  const _ItemsTab({required this.catalog});

  @override
  Widget build(BuildContext context) {
    final colorScheme = Theme.of(context).colorScheme;

    return ListenableBuilder(
      listenable: catalog,
      builder: (context, _) {
        final list = catalog.items;
        if (list.isEmpty) {
          return const Center(child: Text('No remaining items in the list.'));
        }

        return ListView.builder(
          padding: const EdgeInsets.all(12),
          itemCount: list.length,
          itemBuilder: (context, index) {
            final item = list[index];
            final fav = catalog.isFavourite(item.id);

            return Card(
              margin: const EdgeInsets.only(bottom: 10),
              child: ListTile(
                title: Text(item.title),
                subtitle: Text('${item.code} • ${item.summary}'),
                trailing: IconButton(
                  tooltip: fav ? 'Remove from favourites' : 'Add to favourites',
                  onPressed: () => catalog.toggleFavourite(item.id),
                  icon: Icon(
                    fav ? Icons.favorite : Icons.favorite_border,
                    color: fav ? colorScheme.primary : null,
                  ),
                ),
                onTap: () async {
                  final deleted = await Navigator.push<bool>(
                    context,
                    MaterialPageRoute(
                      builder: (_) =>
                          ItemDetailScreen(item: item, catalog: catalog),
                    ),
                  );

                  if (deleted == true && context.mounted) {
                    catalog.deleteItem(item.id);
                    ScaffoldMessenger.of(context).showSnackBar(
                      SnackBar(content: Text('Deleted "${item.title}".')),
                    );
                  }
                },
              ),
            );
          },
        );
      },
    );
  }
}

class _FavouritesTab extends StatelessWidget {
  final SharedCatalogNotifier catalog;

  const _FavouritesTab({required this.catalog});

  @override
  Widget build(BuildContext context) {
    final textTheme = Theme.of(context).textTheme;

    return ListenableBuilder(
      listenable: catalog,
      builder: (context, _) {
        final favs = catalog.favouriteItems;
        return Padding(
          padding: const EdgeInsets.all(16),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.stretch,
            children: [
              Text(
                'Favourites count: ${catalog.favouritesCount}',
                style: textTheme.titleMedium?.copyWith(
                  fontWeight: FontWeight.bold,
                ),
              ),
              const SizedBox(height: 12),
              if (favs.isEmpty)
                const Expanded(
                  child: Center(child: Text('No favourite items yet.')),
                )
              else
                Expanded(
                  child: ListView.builder(
                    itemCount: favs.length,
                    itemBuilder: (context, index) {
                      final item = favs[index];
                      return Card(
                        child: ListTile(
                          title: Text(item.title),
                          subtitle: Text(item.code),
                          trailing: IconButton(
                            onPressed: () => catalog.toggleFavourite(item.id),
                            icon: const Icon(Icons.delete_outline),
                          ),
                          onTap: () async {
                            final deleted = await Navigator.push<bool>(
                              context,
                              MaterialPageRoute(
                                builder: (_) => ItemDetailScreen(
                                  item: item,
                                  catalog: catalog,
                                ),
                              ),
                            );
                            if (deleted == true && context.mounted) {
                              catalog.deleteItem(item.id);
                            }
                          },
                        ),
                      );
                    },
                  ),
                ),
            ],
          ),
        );
      },
    );
  }
}

class _PreviousScreensTab extends StatelessWidget {
  final SharedCatalogNotifier catalog;
  final bool isDark;
  final VoidCallback onToggleTheme;
  final TextTheme textTheme;
  final ColorScheme colorScheme;

  const _PreviousScreensTab({
    required this.catalog,
    required this.isDark,
    required this.onToggleTheme,
    required this.textTheme,
    required this.colorScheme,
  });

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.all(16),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.stretch,
        children: [
          Card(
            color: colorScheme.surfaceContainerHighest,
            child: Padding(
              padding: const EdgeInsets.all(16),
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Text(
                    'Previous Screens (A1 & A2)',
                    style: textTheme.titleLarge,
                  ),
                  const SizedBox(height: 6),
                  Text(
                    'Open A1 to preview theme styling or A2 to test the registration form and validation.',
                    style: textTheme.bodyMedium,
                  ),
                ],
              ),
            ),
          ),
          const SizedBox(height: 16),
          FilledButton.icon(
            onPressed: () {
              Navigator.push(
                context,
                MaterialPageRoute(
                  builder: (_) => A1Screen(
                    catalog: catalog,
                    isDark: isDark,
                    onToggleTheme: onToggleTheme,
                  ),
                ),
              );
            },
            icon: const Icon(Icons.palette),
            label: const Text('Open A1 Screen'),
          ),
          const SizedBox(height: 12),
          OutlinedButton.icon(
            onPressed: () {
              Navigator.push(
                context,
                MaterialPageRoute(
                  builder: (_) => A2RegistrationScreen(
                    catalog: catalog,
                    isDark: isDark,
                    onToggleTheme: onToggleTheme,
                  ),
                ),
              );
            },
            icon: const Icon(Icons.app_registration),
            label: const Text('Open A2 Screen'),
          ),
        ],
      ),
    );
  }
}

// ============================================================================
// 5. Detail Screen (Constructor data + Favourite toggle + Confirmation Dialog)
// ============================================================================
class ItemDetailScreen extends StatelessWidget {
  final CourseItem item;
  final SharedCatalogNotifier catalog;

  const ItemDetailScreen({
    super.key,
    required this.item,
    required this.catalog,
  });

  Future<void> _confirmAndReturn(BuildContext context) async {
    final shouldDelete = await showDialog<bool>(
      context: context,
      builder: (dialogContext) {
        return AlertDialog(
          title: const Text('Confirm Delete'),
          content: Text('Delete "${item.title}"?'),
          actions: [
            TextButton(
              onPressed: () => Navigator.pop(dialogContext, false),
              child: const Text('Cancel'),
            ),
            FilledButton(
              onPressed: () => Navigator.pop(dialogContext, true),
              child: const Text('Delete'),
            ),
          ],
        );
      },
    );

    if (shouldDelete == true && context.mounted) {
      Navigator.pop(context, true);
    }
  }

  @override
  Widget build(BuildContext context) {
    final colorScheme = Theme.of(context).colorScheme;
    final textTheme = Theme.of(context).textTheme;

    return Scaffold(
      appBar: AppBar(
        title: Text(item.code),
        actions: [
          ListenableBuilder(
            listenable: catalog,
            builder: (context, _) {
              final fav = catalog.isFavourite(item.id);
              return IconButton(
                tooltip: fav ? 'Remove from favourites' : 'Add to favourites',
                onPressed: () => catalog.toggleFavourite(item.id),
                icon: Icon(
                  fav ? Icons.favorite : Icons.favorite_border,
                  color: fav ? colorScheme.primary : null,
                ),
              );
            },
          ),
        ],
      ),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: [
            Card(
              color: colorScheme.surfaceContainerHighest,
              child: Padding(
                padding: const EdgeInsets.all(16),
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Text(
                      item.title,
                      style: textTheme.headlineSmall?.copyWith(
                        fontWeight: FontWeight.bold,
                      ),
                    ),
                    const SizedBox(height: 10),
                    Text(item.summary, style: textTheme.bodyLarge),
                  ],
                ),
              ),
            ),
            const SizedBox(height: 16),
            ListenableBuilder(
              listenable: catalog,
              builder: (context, _) {
                final fav = catalog.isFavourite(item.id);
                return FilledButton.icon(
                  onPressed: () => catalog.toggleFavourite(item.id),
                  icon: Icon(fav ? Icons.favorite : Icons.favorite_border),
                  label: Text(
                    fav
                        ? 'Favourited (Total: ${catalog.favouritesCount})'
                        : 'Add to Favourites (Total: ${catalog.favouritesCount})',
                  ),
                );
              },
            ),
            const Spacer(),
            OutlinedButton.icon(
              onPressed: () => _confirmAndReturn(context),
              icon: const Icon(Icons.delete_outline),
              label: const Text('Delete Item'),
            ),
            const SizedBox(height: 8),
            TextButton(
              onPressed: () => Navigator.pop(context, false),
              child: const Text('Back'),
            ),
          ],
        ),
      ),
    );
  }
}

// ============================================================================
// 6. A1 Screen, A2 Screen & Extra Named Route Screen
// ============================================================================
class A1Screen extends StatelessWidget {
  final SharedCatalogNotifier catalog;
  final bool isDark;
  final VoidCallback onToggleTheme;

  const A1Screen({
    super.key,
    required this.catalog,
    required this.isDark,
    required this.onToggleTheme,
  });

  @override
  Widget build(BuildContext context) {
    final colorScheme = Theme.of(context).colorScheme;
    final textTheme = Theme.of(context).textTheme;

    return Scaffold(
      appBar: AppBar(
        title: const Text('A1 Screen - Themes'),
        actions: [
          IconButton(
            onPressed: onToggleTheme,
            icon: Icon(isDark ? Icons.light_mode : Icons.dark_mode),
          ),
        ],
      ),
      drawer: AppDrawer(
        catalog: catalog,
        isDark: isDark,
        onToggleTheme: onToggleTheme,
        currentRouteTag: 'a1',
      ),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: [
            Card(
              color: colorScheme.secondaryContainer,
              child: Padding(
                padding: const EdgeInsets.all(16),
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Text('A1 Theme Styling', style: textTheme.titleLarge),
                    const SizedBox(height: 8),
                    Text(
                      'Colors and text styles come from Theme.of(context) with manual light/dark switching.',
                      style: textTheme.bodyMedium,
                    ),
                  ],
                ),
              ),
            ),
            const SizedBox(height: 16),
            SwitchListTile(
              title: const Text('Dark Mode'),
              value: isDark,
              onChanged: (_) => onToggleTheme(),
            ),
            const Spacer(),
            FilledButton(
              onPressed: () => Navigator.pop(context),
              child: const Text('Back'),
            ),
          ],
        ),
      ),
    );
  }
}

class A2RegistrationScreen extends StatefulWidget {
  final SharedCatalogNotifier catalog;
  final bool isDark;
  final VoidCallback onToggleTheme;

  const A2RegistrationScreen({
    super.key,
    required this.catalog,
    required this.isDark,
    required this.onToggleTheme,
  });

  @override
  State<A2RegistrationScreen> createState() => _A2RegistrationScreenState();
}

class _A2RegistrationScreenState extends State<A2RegistrationScreen> {
  final _formKey = GlobalKey<FormState>();
  final _nameController = TextEditingController();
  final _emailController = TextEditingController();
  final _passwordController = TextEditingController();
  final _phoneController = TextEditingController();

  String? _major;
  bool _obscure = true;
  bool _agreed = false;
  double _level = 3;
  bool _failedOnce = false;

  @override
  void dispose() {
    _nameController.dispose();
    _emailController.dispose();
    _passwordController.dispose();
    _phoneController.dispose();
    super.dispose();
  }

  void _submit() {
    if (!_formKey.currentState!.validate()) {
      setState(() => _failedOnce = true);
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('Please fix the highlighted fields.')),
      );
      return;
    }
    _formKey.currentState!.save();
    ScaffoldMessenger.of(
      context,
    ).showSnackBar(const SnackBar(content: Text('Form validated and saved.')));
    showDialog<void>(
      context: context,
      builder: (ctx) => AlertDialog(
        title: const Text('Registration Summary'),
        content: Text(
          'Name: ${_nameController.text.trim()}\n'
          'Email: ${_emailController.text.trim()}\n'
          'Phone: ${_phoneController.text.trim()}\n'
          'Major: ${_major ?? "-"}\n'
          'Experience: ${_level.round()}/5',
        ),
        actions: [
          FilledButton(
            onPressed: () => Navigator.pop(ctx),
            child: const Text('OK'),
          ),
        ],
      ),
    );
  }

  void _reset() {
    _formKey.currentState?.reset();
    _nameController.clear();
    _emailController.clear();
    _passwordController.clear();
    _phoneController.clear();
    setState(() {
      _major = null;
      _obscure = true;
      _agreed = false;
      _level = 3;
      _failedOnce = false;
    });
  }

  @override
  Widget build(BuildContext context) {
    final colorScheme = Theme.of(context).colorScheme;
    final textTheme = Theme.of(context).textTheme;

    return Scaffold(
      appBar: AppBar(title: const Text('A2 Screen - Registration Form')),
      drawer: AppDrawer(
        catalog: widget.catalog,
        isDark: widget.isDark,
        onToggleTheme: widget.onToggleTheme,
        currentRouteTag: 'a2',
      ),
      body: SingleChildScrollView(
        padding: const EdgeInsets.all(16),
        child: Form(
          key: _formKey,
          autovalidateMode: _failedOnce
              ? AutovalidateMode.onUserInteraction
              : AutovalidateMode.disabled,
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.stretch,
            children: [
              GestureDetector(
                onLongPress: () => _nameController.clear(),
                child: TextFormField(
                  controller: _nameController,
                  decoration: const InputDecoration(
                    labelText: 'Full name (long-press to clear)',
                    border: OutlineInputBorder(),
                  ),
                  validator: (v) {
                    final t = v?.trim() ?? '';
                    if (t.isEmpty) return 'Full name is required';
                    if (t.length < 3) return 'At least 3 characters required';
                    return null;
                  },
                ),
              ),
              const SizedBox(height: 12),
              TextFormField(
                controller: _emailController,
                keyboardType: TextInputType.emailAddress,
                decoration: const InputDecoration(
                  labelText: 'Email',
                  border: OutlineInputBorder(),
                ),
                validator: (v) {
                  final t = v?.trim() ?? '';
                  if (t.isEmpty) return 'Email is required';
                  if (!RegExp(r'^[\w\.-]+@([\w-]+\.)+[\w-]{2,4}$')
                      .hasMatch(t)) {
                    return 'Enter a valid email address';
                  }
                  return null;
                },
              ),
              const SizedBox(height: 12),
              TextFormField(
                controller: _passwordController,
                obscureText: _obscure,
                decoration: InputDecoration(
                  labelText: 'Password',
                  border: const OutlineInputBorder(),
                  suffixIcon: IconButton(
                    onPressed: () => setState(() => _obscure = !_obscure),
                    icon: Icon(
                      _obscure ? Icons.visibility : Icons.visibility_off,
                    ),
                  ),
                ),
                validator: (v) {
                  if (v == null || v.isEmpty) return 'Password is required';
                  if (v.length < 8) return 'At least 8 characters required';
                  return null;
                },
              ),
              const SizedBox(height: 12),
              TextFormField(
                controller: _phoneController,
                keyboardType: TextInputType.number,
                inputFormatters: [FilteringTextInputFormatter.digitsOnly],
                decoration: const InputDecoration(
                  labelText: 'Age or phone (digits only)',
                  border: OutlineInputBorder(),
                ),
                validator: (v) => (v == null || v.trim().isEmpty)
                    ? 'This field is required'
                    : null,
              ),
              const SizedBox(height: 12),
              DropdownButtonFormField<String>(
                initialValue: _major,
                decoration: const InputDecoration(
                  labelText: 'Major',
                  border: OutlineInputBorder(),
                ),
                items: const [
                  DropdownMenuItem(
                    value: 'CS',
                    child: Text('Computer Science'),
                  ),
                  DropdownMenuItem(
                    value: 'SE',
                    child: Text('Software Engineering'),
                  ),
                ],
                validator: (v) => v == null ? 'Please select a major' : null,
                onChanged: (v) => setState(() => _major = v),
              ),
              const SizedBox(height: 12),
              Text('Experience level: ${_level.round()}/5'),
              Slider(
                value: _level,
                min: 1,
                max: 5,
                divisions: 4,
                label: '${_level.round()}',
                onChanged: (v) => setState(() => _level = v),
              ),
              FormField<bool>(
                initialValue: _agreed,
                validator: (v) =>
                    v == true ? null : 'You must accept the terms',
                builder: (field) => Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    CheckboxListTile(
                      contentPadding: EdgeInsets.zero,
                      controlAffinity: ListTileControlAffinity.leading,
                      title: const Text('I accept the terms and conditions'),
                      value: _agreed,
                      onChanged: (val) {
                        final next = val ?? false;
                        setState(() => _agreed = next);
                        field.didChange(next);
                      },
                    ),
                    if (field.hasError)
                      Text(
                        field.errorText!,
                        style: textTheme.bodySmall?.copyWith(
                          color: colorScheme.error,
                        ),
                      ),
                  ],
                ),
              ),
              const SizedBox(height: 12),
              Row(
                children: [
                  Expanded(
                    child: FilledButton(
                      onPressed: _submit,
                      child: const Text('Submit'),
                    ),
                  ),
                  const SizedBox(width: 10),
                  Expanded(
                    child: OutlinedButton(
                      onPressed: _reset,
                      child: const Text('Reset'),
                    ),
                  ),
                ],
              ),
            ],
          ),
        ),
      ),
    );
  }
}

class ExtraNavInfoScreen extends StatelessWidget {
  const ExtraNavInfoScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Extra Named Route')),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: [
            const Text(
              'This screen was opened via a named route (/about-nav) for comparison as noted in the README.',
            ),
            const SizedBox(height: 16),
            FilledButton(
              onPressed: () => Navigator.pop(context),
              child: const Text('Back'),
            ),
          ],
        ),
      ),
    );
  }
}
