# Bloc

## Cubit

```dart
import 'package:bloc/bloc.dart';

class CounterCubit extends Cubit<int> {
  CounterCubit() : super(0);

  void increment() => emit(state + 1);
}

void main() {
  final cubit = CounterCubit();
  print(cubit.state);
  cubit.increment();
  print(cubit.state);
  cubit.close();
}
```

Ausgabe:

```
0
1
```

### Anmerkungen

* Ein Cubit besitzt auch einen Stream, den man abhören kann:

    ```dart
    Future<void> main() async {
      final cubit = CounterCubit();
      final subscription = cubit.stream.listen((event) {
        print(event); // >> 1
      });
      cubit.increment();
      await Future.delayed(Duration.zero);
      await subscription.cancel();
      await cubit.close();
    }
    ```

## BLoC

```dart
import 'package:bloc/bloc.dart';

abstract class CounterEvent {}

class CounterIncrementPressed extends CounterEvent {}

class CounterBloc extends Bloc<CounterEvent, int> {
  CounterBloc() : super(0) {
    on<CounterIncrementPressed>((event, emit) => emit(state + 1));
  }
}

Future<void> main() async {
  final bloc = CounterBloc();
  print(bloc.state);
  bloc.add(CounterIncrementPressed());
  await Future.delayed(Duration.zero);
  print(bloc.state);
  await bloc.close();
}
```

Ausgabe:

```
0
1
```

### Anmerkungen

* Ein BLoC besitzt auch einen Stream, den man abhören kann:

    ```dart
    Future<void> main() async {
      final bloc = CounterBloc();
      final subscription = bloc.stream.listen((event) {
        print(event); // >> 1
      });
      bloc.add(CounterIncrementPressed());
      await Future.delayed(Duration.zero);
      await subscription.cancel();
      await bloc.close();
    }
    ```

Ein BLoC besteht aus drei Komponenten, z. B. *Counter*:

* Event: `abstract class CounterEvent extends Equatable` und dessen Ableitungen, z. B. `CounterIncrementPressed`

* State: `abstract class CounterState extends Equatable` und dessen Ableitungen, z. B. `CounterInitial`

* BLoC: `class TimerBloc extends Bloc<CounterEvent, CounterState>` und darin Methoden die über `on<Event>(...)` regeln, was passieren soll, wenn ein bestimmtes Ereignis eintritt. Hier kann ich auch noch einen Stream einbauen, den der BLoC über eine *Subscription* abhört und sich darüber selbst Events zuschickt. So könnte beispielsweise ein Stream jede Sekunde ein `CounterIncrementPressed`-Event abschicken.


<a><img src="images/bloc-counter.gif" width=300></a> 