hi

```
# /etc/systemd/system/twilight-sunshine.service

[Unit]
Description=twilight: manager of userspace sunshine services

After=network.target


[Service]
ConfigurationDirectory=TWILIGHT/sunshine
# INFO: ConfigurationDirectory= sets environment "${CONFIGURATION_DIRECTORY}=/etc/TWILIGHT/sunshine"
ConfigurationDirectoryMode=0755

Type=exec

ExecStartPre=chmod --verbose --recursive o+r '${CONFIGURATION_DIRECTORY}'

ExecStart=perl -- /home/shkiper/Downloads/routines/files/usr/local/lib/systemd/system/sunshine/twilight-sunshine.pl

Restart=on-success


[Install]
WantedBy=multi-user.target





#!/usr/bin/perl

# /usr/local/lib/twilight/twilight-sunshine.pl

# INFO: /usr/lib/x86_64-linux-gnu/perl-base
# INFO: /usr/lib/x86_64-linux-gnu/perl/5.40.1
# INFO: /usr/lib/x86_64-linux-gnu/perl5/5.40
# INFO: /usr/share/perl5
# INFO: /usr/share/perl/5.40.1

use strict ;
use warnings ;

use Net::DBus ;
use Net::DBus::Reactor ;

use v5.36 ;
##use English ;
##use Data::Dumper ;

use constant {

	PROJECT_CODENAME => 'TWILIGHT' ,

  SYSTEM_DBUS_SEAT_NAME => 'seat0' ,

  SESSION_DBUS_POLICY_LOCATION => '/etc/dbus-1/session.d' ,

  SESSION_DBUS_POLICY_HEADER => '<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE busconfig PUBLIC
"-//freedesktop//DTD D-BUS Bus Configuration 1.0//EN"
"http://www.freedesktop.org/standards/dbus/1.0/busconfig.dtd">' ,

  SUNSHINE_SERVICE_ID => 'twilight-sunshine-transient.service' ,

	# INFO: Use this port to connect with Moonlight
	SUNSHINE_CONFIG_PORT => 47989 ,

  SEMAPHORE_MASK_on_demand                  => 0x1 ,
  SEMAPHORE_MASK_seat_PropertiesChanged     => 0x2 ,
  SEMAPHORE_MASK_service_PropertiesChanged  => 0x4 ,
  SEMAPHORE_MASK_user_UserRemoved           => 0x8 ,

	EXIT_CODE_do_restart => 0 ,
	EXIT_CODE_do_not_restart => 1 ,
} ;

use constant {

	SERVICE_RUNTIMEDIRECTORY => PROJECT_CODENAME . '/sunshine' ,
} ;

use constant {

	# INFO: CPU/RAM usage balance
	# INFO: twilight-sunshine.service do sets environment "${CONFIGURATION_DIRECTORY} = /etc/TWILIGHT/sunshine"
	SUNSHINE_SOURCE_CONFIG_LOCATION => defined( $ENV{CONFIGURATION_DIRECTORY} ) ? $ENV{CONFIGURATION_DIRECTORY} : ( '/etc/' . SERVICE_RUNTIMEDIRECTORY ) ,
} ;

# main()

my $timeout_semaphore = 0x0 ;

my %users_handlers ;

my %sessions_handlers ;

my $transient_service_properties = [

	# [Unit]
	[ 'Description', 'twilight: sunshine stream host' ] ,

	# [Service]
	##[ 'SyslogLevel', Net::DBus::dbus_int32( 7 ) ] ,

	[ 'RuntimeDirectory', [ SERVICE_RUNTIMEDIRECTORY ] ] ,

	[ 'RuntimeDirectoryMode', Net::DBus::dbus_uint32( 448 ) ] ,

	##[ 'Environment', [
##'SUNSHINE_CONFIG_CONTENT=address_family = both
##port = ' . SUNSHINE_CONFIG_PORT . '
##origin_web_ui_allowed = wan'
	##] ] ,

	[ 'Type', 'exec' ] ,

	[ 'ExecStartPre', [
		Net::DBus::dbus_struct( [ 'cp', [ 'cp', '--verbose', '--recursive', '--no-target-directory', SUNSHINE_SOURCE_CONFIG_LOCATION, '${RUNTIME_DIRECTORY}' ] , Net::DBus::dbus_boolean( 0 ) ] ) ,

		Net::DBus::dbus_struct( [@@@ 'chmod', [ 'chmod', '--verbose', '0600', '${RUNTIME_DIRECTORY}/pkey.pem' ] , Net::DBus::dbus_boolean( 1 ) ] ) ,

		Net::DBus::dbus_struct( [ 'chmod', [ 'chmod', '--verbose', '0644', '${RUNTIME_DIRECTORY}/cert.pem' ] , Net::DBus::dbus_boolean( 1 ) ] ) ,
	] ] ,

	[ 'ExecStart', [ Net::DBus::dbus_struct( [
		'/usr/bin/sunshine', [
			'/usr/bin/sunshine' ,
			##'-1' ,
			'log_path=${RUNTIME_DIRECTORY}/sunshine.log' ,
			'file_apps=${RUNTIME_DIRECTORY}/apps.json' ,
			'cert=${RUNTIME_DIRECTORY}/cert.pem' ,
			'pkey=${RUNTIME_DIRECTORY}/pkey.pem' ,
			'file_state=${RUNTIME_DIRECTORY}/sunshine_state.json' ,
			'address_family=both' ,
			'port=' . SUNSHINE_CONFIG_PORT ,
			'origin_web_ui_allowed=wan' ,
			'${RUNTIME_DIRECTORY}/sunshine.conf' ,
		] ,
		Net::DBus::dbus_boolean( 0 )
	] ) ] ] ,

	[ 'ExecStartPost', [

		# INFO: wait about 30s (2+4+8+16) for response from sunshine webUI
		Net::DBus::dbus_struct( [ 'curl', [ 'curl', '--retry', '5', '--retry-all-errors', '--insecure', 'https://loca@@@lhost:' . ( SUNSHINE_CONFIG_PORT + 1 ) ] , Net::DBus::dbus_boolean( 0 ) ] ) ,
	] ] ,

	# INFO: Restart=no
] ;

my $system_dbus_obj = Net::DBus->system ;

my $system_dbus_login1_obj = $system_dbus_obj->get_service( 'org.freedesktop.login1' ) ;

my $system_dbus_login1_Manager_obj = $system_dbus_login1_obj->get_object( '/org/freedesktop/login1', 'org.freedesktop.login1.Manager' ) ;

my $system_dbus_login1_seat_auto_dbus_path = $system_dbus_login1_Manager_obj->GetSeat( SYSTEM_DBUS_SEAT_NAME ) ;

##my $system_dbus_login1_seat_auto_Seat_obj = $system_dbus_login1_obj->get_object( SYSTEM_DBUS_SEAT_PATH, 'org.freedesktop.login1.Seat' ) ;
my $system_dbus_login1_seat_auto_Seat_obj = $system_dbus_login1_obj->get_object( $system_dbus_login1_seat_auto_dbus_path, 'org.freedesktop.login1.Seat' ) ;

warn( "INFO: ", "working on [" . $system_dbus_login1_seat_auto_Seat_obj->Id . "] seat", "\n" ) ;

my $system_dbus_login1_seat_auto_Properties_obj = $system_dbus_login1_obj->get_object( $system_dbus_login1_seat_auto_dbus_path, 'org.freedesktop.DBus.Properties' ) ;

$system_dbus_login1_Manager_obj->connect_to_signal( 'SessionRemoved', \&handler_SessionRemoved_signal ) ;

$system_dbus_login1_Manager_obj->connect_to_signal( 'UserRemoved', \&handler_UserRemoved_signal ) ;

$system_dbus_login1_seat_auto_Properties_obj->connect_to_signal( 'PropertiesChanged', \&handler_seat_PropertiesChanged_signal ) ;

my $reactor = Net::DBus::Reactor->main() ;

my $reactor_timeout_obj = $reactor->add_timeout( 1000, \&handler_Reactor_timeout, 0 ) ;

toggle_timeout_semaphore( 1, SEMAPHORE_MASK_on_demand ) ;

$reactor->run() ;

exit( EXIT_CODE_do_restart ) ;



sub toggle_timeout_semaphore( $bit_state, $bit_mask ){

  $reactor->{timeouts}->[$reactor_timeout_obj]->{last_fired} = $reactor->_now() ;

  if( $bit_state ){

    $timeout_semaphore |= $bit_mask ;

    $reactor->toggle_timeout( $reactor_timeout_obj, 1 ) ;
  }
  else {

    $timeout_semaphore &= ~$bit_mask ;
  }

  if( $timeout_semaphore > 0x0 ){$reactor->toggle_timeout( $reactor_timeout_obj, 1 ) ;
  }
  else {

    $reactor->toggle_timeout( $reactor_timeout_obj, 0 ) ;
  }
}



sub handler_seat_PropertiesChanged_signal ( $signal_interface, $signal_state, $signal_condition ){

  unless( defined( $signal_state->{ActiveSession} ) and ( $signal_state->{ActiveSession}->[1] ne '/' ) ){

    toggle_timeout_semaphore( 0, SEMAPHORE_MASK_seat_PropertiesChanged ) ;

    warn( "WARNING: ignore empty signal from [" . $system_dbus_login1_seat_auto_Seat_obj->Id . "] seat. Return", "\n" ) ;
    return( 0 ) ;
  }

  toggle_timeout_semaphore( 1, SEMAPHORE_MASK_seat_PropertiesChanged ) ;
}



sub handler_service_PropertiesChanged_signal( $signal_interface, $signal_state, $signal_condition ){

  # skip Unit ACTIVE states: activating, deactivating, maintenance, reloading, refreshing
  unless( defined( $signal_state->{ActiveState} ) and grep { $_ eq $signal_state->{ActiveState} } ( 'active', 'inactive', 'failed' ) ){

    toggle_timeout_semaphore( 0, SEMAPHORE_MASK_service_PropertiesChanged ) ;

    # warn( "WARNING: ignore transient signals from [" . $sunshine_service_id . "] service. Return", "\n" ) ;
    return( 0 ) ;
  }

##print( "SERVICE: signal argument: ", $signal_state->{ActiveState}, "\n" ) ;

  toggle_timeout_semaphore( 1, SEMAPHORE_MASK_service_PropertiesChanged ) ;
}



sub handler_UserRemoved_signal ( $signal_uid, $signal_object_path ){ # INFO: uid==1001, object_path=="/org/freedesktop/login1/user/_1001"

  if( exists $users_handlers{ $signal_object_path } ){

    warn( "INFO: ", "remove cached handlers for user with [" . $signal_object_path . "] dbus path", "\n" ) ;
    delete( $users_handlers{ $signal_object_path } ) ;
  }

  toggle_timeout_semaphore( 1, SEMAPHORE_MASK_user_UserRemoved ) ;
}



sub handler_SessionRemoved_signal ( $signal_session_id, $signal_object_path ){

  if( exists $sessions_handlers{ $signal_object_path } ){

    warn( "INFO: ", "remove cached handlers for session with [" .$signal_object_path . "] dbus path", "\n" ) ;
    delete( $sessions_handlers{ $signal_object_path } ) ;
  }

  toggle_timeout_semaphore( 0, 0x0 ) ;
}



sub handler_Reactor_timeout {

##print( "TIMEOUT: ", $reactor->{timeouts}->[$reactor_timeout_obj]->{interval}, " SEMAPHORE: ", $timeout_semaphore, "\n" ) ;

  $reactor->toggle_timeout( $reactor_timeout_obj, 0 ) ;

  unless( $timeout_semaphore > 0x0 ){

    return( 0 ) ;
  }

  $timeout_semaphore = 0x0 ;

  manage_transient_service() ;
}



sub setup_session_dbus_policy {

  my $session_dbus_policy_username = defined( $ENV{USER} ) ? $ENV{USER} : $ENV{LOGNAME} ;

  my $session_dbus_policy_path = SESSION_DBUS_POLICY_LOCATION . '/' .'twilight-supervisory-' . $session_dbus_policy_username . '.conf' ;

  my $session_dbus_policy_content = SESSION_DBUS_POLICY_HEADER . "\n<busconfig>\n<policy context=\"mandatory\">\n<allow user=\"" . $session_dbus_policy_username . "\"/>\n</policy>\n</busconfig>" ;

  my $session_dbus_policy_handler
```

```
= undef ;

  open( $session_dbus_policy_handler, '>', $session_dbus_policy_path )
  or
  do {

    warn( "ERROR: ", "cannot write to file: " . $session_dbus_policy_path . ": " . $!, "\n" ) ;
    warn( "\nINFO: ", "consider manually create a file with path:\n" . $session_dbus_policy_path . "\n\nwith content:\n" . $session_dbus_policy_content, "\n\n" ) ;
    return( EXIT_CODE_do_not_restart ) ;
  } ;

  print( $session_dbus_policy_handler ( $session_dbus_policy_content, "\n" ) ) ;

  warn( "\nINFO: ", "confirm file with path:\n" . $session_dbus_policy_path . "\n\nwith content:\n" . $session_dbus_policy_content, "\n\n" ) ;

  if( defined( $session_dbus_policy_handler ) ){

    close( $session_dbus_policy_handler ) ;
  }

  return( EXIT_CODE_do_restart ) ;
}



sub get_user_handlers {

  my $target_user_dbus_path = shift ;

  if( exists $users_handlers{ $target_user_dbus_path } ){

    # warn( "INFO: ", "discovery cached handlers for user with [" . $target_user_dbus_path . "] dbus path. Return", "\n" ) ;
    return( $users_handlers{ $target_user_dbus_path } ) ;
  }

  my $system_dbus_login1_User_obj = $system_dbus_login1_obj->get_object( $target_user_dbus_path, 'org.freedesktop.login1.User' ) ;

  my $session_dbus_obj = undef ;

  eval {

    $session_dbus_obj = Net::DBus->new( 'unix:path=' . $system_dbus_login1_User_obj->RuntimePath . '/bus' ) ; # assuming that session dbus socket path is "${XDG_RUNTIME_DIR}/bus"
  } ;

  if( $@ ){

    warn( "ERROR: ", $@ ) ;

    my $exit_code = setup_session_dbus_policy() ;

    ##die( "INFO: ", "consider apply listed recomendations and restart the application. Exit", "\n" ) ;
    warn( "WARNING: ", "consider apply listed recomendations and restart the application. Exit", "\n" ) ;
    exit( $exit_code ) ;
  }

  my $session_dbus_systemd1_obj = $session_dbus_obj->get_service( 'org.freedesktop.systemd1' ) ;

  my $session_dbus_systemd1_Manager_obj = $session_dbus_systemd1_obj->get_object( '/org/freedesktop/systemd1', 'org.freedesktop.systemd1.Manager' ) ;

  $session_dbus_systemd1_Manager_obj->Reload() ;

  $session_dbus_systemd1_Manager_obj->Subscribe() ;

  my $session_dbus_service_dbus_path = $session_dbus_systemd1_Manager_obj->LoadUnit( SUNSHINE_SERVICE_ID ) ;

  $users_handlers{ $target_user_dbus_path } = {

    user_User_obj          => $system_dbus_login1_User_obj ,
    session_Manager_obj    => $session_dbus_systemd1_Manager_obj ,
    service_Properties_obj => $session_dbus_systemd1_obj->get_object( $session_dbus_service_dbus_path, 'org.freedesktop.DBus.Properties' ) ,
    service_Unit_obj       => $session_dbus_systemd1_obj->get_object( $session_dbus_service_dbus_path, 'org.freedesktop.systemd1.Unit' ) ,
  } ;

  return( $users_handlers{ $target_user_dbus_path } ) ;
}


sub get_session_handlers {

  my $target_session_dbus_path = shift ;

  if( $target_session_dbus_path eq '/' ){

    warn( "WARNING: ignore session with [" . $target_session_dbus_path . "] dbus path. Return", "\n" ) ;
    return( undef ) ;
  }

  if( exists $sessions_handlers{ $target_session_dbus_path } ){

    # warn( "INFO: ", "discovery cached handlers for session with [" . $target_session_dbus_path . "] dbus path. Return", "\n" ) ;
    return( $sessions_handlers{ $target_session_dbus_path } ) ;
  }

  my $system_dbus_login1_the_session_obj = $system_dbus_login1_obj->get_object( $target_session_dbus_path, 'org.freedesktop.login1.Session' ) ;

  $sessions_handlers{ $target_session_dbus_path } = {

		session_Display => $system_dbus_login1_the_session_obj->Display ,
    user_dbus_path  => $system_dbus_login1_the_session_obj->User->[1] ,
  } ;

  return( $sessions_handlers{ $target_session_dbus_path } ) ;
}


sub manage_transient_service {

  foreach my $the_user_attrs ( @{ $system_dbus_login1_Manager_obj->ListUsers } ){

    my $user_handlers = get_user_handlers( $the_user_attrs->[2] ) ;

    unless( $user_handlers->{user_User_obj}->State eq 'closing' ){

      next ;
    } ;

    warn( "INFO: ", "wait for [" . $the_user_attrs->[1] . "] user closing. Return", "\n" ) ;
    return( EXIT_CODE_do_restart ) ; # wait for signal 'UserRemoved'
  }

  my $foreground_session_pack = get_session_handlers( $system_dbus_login1_seat_auto_Seat_obj->ActiveSession->[1] ) ;

  unless( defined $foreground_session_pack ){

    warn( "WARNING: ", "handlers are undefined for session with [" . $system_dbus_login1_seat_auto_Seat_obj->ActiveSession->[0] . "] id. Return", "\n" ) ;
    return( EXIT_CODE_do_restart ) ; # where is no active session. Wait for changes
  } ;

	# INFO: Desktop, Display, Service, Type
  if( $foreground_session_pack->{session_Display} eq '' ){

    warn( "WARNING: ", "display is undefined for session with [" . $system_dbus_login1_seat_auto_Seat_obj->ActiveSession->[0] . "] id. Return", "\n" ) ;
    return( EXIT_CODE_do_restart ) ; # where is no valid session. Wait for changes
  } ;

  my $foreground_user_pack = get_user_handlers( $foreground_session_pack->{user_dbus_path} ) ;

  warn("INFO: ", "active session with [" . $system_dbus_login1_seat_auto_Seat_obj->ActiveSession->[0] . "] id for [" . $foreground_user_pack->{user_User_obj}->Name . "] user", "\n" ) ;

# CONNECT TO FOREGROUND USER'S SIGNAL
  unless( defined $foreground_user_pack->{signal_id} ){

    warn( "INFO: ", "connect to signals from [" . $foreground_user_pack->{service_Unit_obj}->Id . "] service under [" . $foreground_user_pack->{user_User_obj}->Name . "] user", "\n" ) ; # session: $system_dbus_login1_seat_auto_Seat_obj->ActiveSession->[0]

    $foreground_user_pack->{signal_id} = $foreground_user_pack->{service_Properties_obj}->connect_to_signal( 'PropertiesChanged', \&handler_service_PropertiesChanged_signal ) ;
  }

  if( $foreground_user_pack->{service_Unit_obj}->ActiveState eq 'active' ){

    warn( "WARNING: ", "[" . $foreground_user_pack->{service_Unit_obj}->Id . "] service in [" . $foreground_user_pack->{service_Unit_obj}->ActiveState . "] state under [" . $foreground_user_pack->{user_User_obj}->Name . "]user. Return", "\n" ) ;
    return( EXIT_CODE_do_restart ) ; # nothing to do. Wait for changes
  } ;


  foreach my $the_background_user_attrs ( grep{ $_->[0] ne $foreground_user_pack->{user_User_obj}->UID } @{ $system_dbus_login1_Manager_obj->ListUsers } ){

# GET BACKGROUND USER'S HANDLERS
    my $backgroud_user_pack = get_user_handlers( $the_background_user_attrs->[2] ) ;

# STOP BACKGROUND USER'S SERVICE
    unless( grep { $_ eq $backgroud_user_pack->{service_Unit_obj}->ActiveState } ( 'inactive', 'failed' ) ){ # assuming that service: Type=exec

      unless( defined $backgroud_user_pack->{signal_id} ){

        warn( "INFO: ", "connect to signals from [" . $backgroud_user_pack->{service_Unit_obj}->Id . "] service under [" . $backgroud_user_pack->{user_User_obj}->Name . "] user. Continue", "\n" ) ;

        $backgroud_user_pack->{signal_id} = $backgroud_user_pack->{service_Properties_obj}->connect_to_signal( 'PropertiesChanged', \&handler_service_PropertiesChanged_signal ) ;
      }warn( "INFO: ", "[" . $backgroud_user_pack->{service_Unit_obj}->Id . "] service in [" . $backgroud_user_pack->{service_Unit_obj}->ActiveState . "] state under [" . $backgroud_user_pack->{user_User_obj}->Name . "] user. Continue", "\n" ) ;

      # INFO: skip Unit ACTIVE states: activating, deactivating, maintenance, reloading, refreshing
      if( $backgroud_user_pack->{service_Unit_obj}->ActiveState eq 'active' ){ # assuming that service: Type=exec
        warn( "ACTION: ", "stop [" . $backgroud_user_pack->{service_Unit_obj}->Id . "] service under [" . $backgroud_user_pack->{user_User_obj}->Name . "] user", "\n" ) ;
        $backgroud_user_pack->{service_Unit_obj}->Stop( 'replace' ) ;
      }

      return( EXIT_CODE_do_restart ) ; # wait for signal 'PropertiesChanged' from backgroud user
    }

# DISCONNECT FROM BACKGROUND USERS SIGNALS
    if( defined $backgroud_user_pack->{signal_id} ){

      warn( "INFO: ", "disconnect from signals from [" . $backgroud_user_pack->{service_Unit_obj}->Id . "] service under [" . $backgroud_user_pack->{user_User_obj}->Name . "] user", "\n" ) ; # session: $the_background_user_attrs->[0]

      $backgroud_user_pack->{service_Properties_obj}->disconnect_from_signal( 'PropertiesChanged', $backgroud_user_pack->{signal_id} ) ;

      $backgroud_user_pack->{signal_id} = undef ;
    } ;
  } ;

  # skip Unit ACTIVE states: activating, deactivating, maintenance, reloading, refreshing
  unless( grep { $_ eq $foreground_user_pack->{service_Unit_obj}->ActiveState } ( 'inactive', 'failed' ) ){ # assuming that service: Type=exec

    return( EXIT_CODE_do_restart ) ; # wait for signal 'PropertiesChanged' from foreground user
  } ;

	# INFO: reset service if it stuck in failed state
  ##eval{

  	##$foreground_user_pack->{session_Manager_obj}->ResetFailedUnit( SUNSHINE_SERVICE_ID ) ;
  ##} ;
  if( $foreground_user_pack->{service_Unit_obj}->ActiveState eq 'failed' ){

		warn( "ACTION: ", "reset failed [" . $foreground_user_pack->{service_Unit_obj}->Id ."] service under [" . $foreground_user_pack->{user_User_obj}->Name . "] user", "\n" ) ;
  	$foreground_user_pack->{service_Unit_obj}->ResetFailed() ;
  } ;

  warn( "ACTION: ", "start [" . $foreground_user_pack->{service_Unit_obj}->Id . "] service under [" . $foreground_user_pack->{user_User_obj}->Name . "] user", "\n" ) ; # INFO: session: $system_dbus_login1_seat_auto_Seat_obj->ActiveSession->[0]

  ##$foreground_user_pack->{service_Unit_obj}->Start( 'replace' ) ;

	# INFO: shkiper@worker03:~$ busctl --verbose --user call org.freedesktop.systemd1 /org/freedesktop/systemd1 org.freedesktop.systemd1.Manager StartTransientUnit 'ssa(sv)a(sa(sv))' 'temp_run.service' 'fail' 5 Description 's' 'OPANA' Documentation 'as' 1 'man:twilight-agent(1)' Type 's' 'exec' Environment 'as' 1 'PPAATTHH=/bin/null' ExecStart "a(sasb)" 1 /usr/bin/sleep 2 /usr/bin/sleep 1 true 0
	$foreground_user_pack->{session_Manager_obj}->StartTransientUnit( SUNSHINE_SERVICE_ID, 'replace', $transient_service_properties, [] ) ;

  return( EXIT_CODE_do_restart ) ; # wait for signal 'PropertiesChanged'
}





# /etc/systemd/system/twilight-moonlight.service

[Unit]
Description=twilight: manager of moonlight service

After=network.target


[Service]
ConfigurationDirectory=TWILIGHT/moonlight
# INFO: ConfigurationDirectory= do sets environment "${CONFIGURATION_DIRECTORY}=/etc/TWILIGHT/moonlight"
ConfigurationDirectoryMode=0755

Type=exec

ExecStartPre=chmod --verbose --recursive o+r '${CONFIGURATION_DIRECTORY}'

ExecStart=perl -- /home/shkiper/Downloads/routines/files/usr/local/lib/systemd/system/moonlight/twilight-moonlight.pl

##Restart=on-success
Restart=no


[Install]
WantedBy=multi-user.target





#!/usr/bin/perl

# /usr/local/lib/twilight/twilight-moonlight.pl

use strict ;
use warnings ;

use Fcntl ;
use Net::DBus ;
use Net::DBus::Reactor ;

use v5.36 ;
##use English ;
##use Data::Dumper ;

use constant {

  PROJECT_CODENAME => 'TWILIGHT' ,

  SYSTEM_DBUS_SEAT_NAME => 'seat0' ,

	#INFO: loginctl seat-status seat0: /sys/devices/platform/i8042/serio0/input/input0
  KEYBOARD_DEVICE_PATH => '/dev/input/by-path/platform-i8042-serio-0-event-kbd' ,

  SEMAPHORE_MASK_on_demand                  => 0x1 ,
  #SEMAPHORE_MASK_seat_PropertiesChanged     => 0x2 ,
  SEMAPHORE_MASK_service_PropertiesChanged  => 0x4 ,
  #SEMAPHORE_MASK_user_UserRemoved           => 0x8 ,

  MOONLIGHT_SERVICE_ID => 'twilight-moonlight-transient.service' ,

  WHIPTAIL_MENU_BACKTITLE => '|   UP, DOWN: select an item   |   ENTER: activate an item   |   ESC: quit   |' ,
  WHIPTAIL_MENU_TITLE => 'Twilight: remote desktop' ,
  WHIPTAIL_MENU_TEXT => 'choose desired profile' ,

	EXIT_CODE_do_restart => 0 ,
	EXIT_CODE_do_not_restart => 1 ,
} ;

use constant {

	SERVICE_RUNTIMEDIRECTORY => PROJECT_CODENAME . '/moonlight' ,
} ;

use constant {

	# INFO: assuming that RuntimeDirectory= automatic directory creation below [/run/] path
	SERVICE_WORKINGDIRECTORY => '/run/' . SERVICE_RUNTIMEDIRECTORY ,

	# INFO: CPU/RAM usage balance
	# INFO: twilight-moonlight.service do sets environment "${CONFIGURATION_DIRECTORY} = /etc/TWILIGHT/moonlight"
	MOONLIGHT_SOURCE_CONFIG_LOCATION => defined( $ENV{CONFIGURATION_DIRECTORY} ) ? $ENV{CONFIGURATION_DIRECTORY} : ( '/etc/' . SERVICE_RUNTIMEDIRECTORY ) ,
} ;

use constant {

	SERVICE_ENVIRONMENTFILE => SERVICE_WORKINGDIRECTORY . '/twilight.env' ,
} ;

# main()

# INFO: alt+shift+a
my @twilight_hotkeys = ( 30, 42, 56 ) ;

# INFO: --1080 --fps --bitrate --packet-size --display --no-vsync --no-quit-after --no-absolute-mouse --no-touchscreen-trackpad --no-game-optimization --no-audio-on-host --no-frame-pacing --no-mute-on-focus-loss --no-reverse-scroll-direction --no-keep-awake --no-performance-overlay
# INFO: --capture-system-keys: "never","fullscreen","always"
# INFO: --video-codec: "auto","H.264","HEVC"
# INFO: --video-decoder: "auto","software","hardware"
# INFO: --audio-config: "stereo"
# INFO: stream host app
my @whiptail_menu_list = (

	# INFO: firstelement gets as default arguments values for initial moonlight launch
  'MOONLIGHT_STREAM_ARGS=--platform linuxfb --video-decoder hardware --1080 --fps 30 --bitrate  8000                        --absolute-mouse stream worker03 Desktop' ,
  'workerXX Desktop: preset RPI2' ,
  'MOONLIGHT_STREAM_ARGS=--platform linuxfb --video-decoder hardware --1080 --fps 60 --bitrate 21000         --frame-pacing --absolute-mouse stream worker03 Desktop' ,
  'workerXX Desktop: preset RPI3' ,
  'MOONLIGHT_STREAM_ARGS=--platform linuxfb --video-decoder hardware --1080 --fps 60 --bitrate 42000 --vsync --frame-pacing --absolute-mouse stream worker03 Desktop' ,
  'workerXX Desktop: preset RPI4' ,
# TODO: poweroff the thinclient
) ;

my $timeout_semaphore = 0x0 ;

my $system_dbus_obj = Net::DBus->system ;

my $system_dbus_login1_obj = $system_dbus_obj->get_service( 'org.freedesktop.login1' ) ;
my $system_dbus_login1_Manager_obj = $system_dbus_login1_obj->get_object( '/org/freedesktop/login1', 'org.freedesktop.login1.Manager' ) ;
my $system_dbus_login1_seat_auto_Seat_obj = $system_dbus_login1_obj->get_object( $system_dbus_login1_Manager_obj->GetSeat( SYSTEM_DBUS_SEAT_NAME ), 'org.freedesktop.login1.Seat' ) ;

warn( "INFO: ", "working on [" . $system_dbus_login1_seat_auto_Seat_obj->Id . "] seat", "\n" ) ;

my $system_dbus_systemd1_obj = $system_dbus_obj->get_service( 'org.freedesktop.systemd1' ) ;
my $system_dbus_systemd1_Manager_obj = $system_dbus_systemd1_obj->get_object( '/org/freedesktop/systemd1', 'org.freedesktop.systemd1.Manager' ) ;

# TODO: wait while system booting
unless( grep{ $_ eq $system_dbus_systemd1_Manager_obj->SystemState } ( 'running', 'degraded' ) ){

  warn( "WARNING: ", "the system not ready with [" . $system_dbus_systemd1_Manager_obj->SystemState . "] status. Exit", "\n" ) ;
	exit( EXIT_CODE_do_restart ) ;
} ;

$system_dbus_systemd1_Manager_obj->Subscribe() ;

my $system_dbus_service_dbus_path = $system_dbus_systemd1_Manager_obj->LoadUnit( MOONLIGHT_SERVICE_ID ) ;

my $system_dbus_service_Properties_obj = $system_dbus_systemd1_obj->get_object( $system_dbus_service_dbus_path, 'org.freedesktop.DBus.Properties' ) ;

my $service_signal_id = $system_dbus_service_Properties_obj->connect_to_signal( 'PropertiesChanged', \&handler_service_PropertiesChanged_signal ) ;

my $system_dbus_service_Unit_obj = $system_dbus_systemd1_obj->get_object( $system_dbus_service_dbus_path, 'org.freedesktop.systemd1.Unit' ) ,

my $reactor = Net::DBus::Reactor->main() ;

my $reactor_timeout_obj = $reactor->add_timeout( 1000, \&handler_Reactor_timeout, 0 ) ;

toggle_timeout_semaphore( 1, SEMAPHORE_MASK_on_demand ) ;

$reactor->run() ;

exit( EXIT_CODE_do_restart ) ;



sub toggle_timeout_semaphore( $bit_state, $bit_mask ){

  $reactor->{timeouts}->[$reactor_timeout_obj]->{last_fired} = $reactor->_now() ;

  if( $bit_state ){

    $timeout_semaphore |= $bit_mask ;

    $reactor->toggle_timeout( $reactor_timeout_obj, 1 ) ;
  }
  else {

    $timeout_semaphore &= ~$bit_mask ;
  }

  if( $timeout_semaphore > 0x0 ){

    $reactor->toggle_timeout( $reactor_timeout_obj, 1 ) ;
  }
  else {

    $reactor->toggle_timeout( $reactor_timeout_obj, 0 ) ;
  }
}



sub handler_service_PropertiesChanged_signal( $signal_interface, $signal_state, $signal_condition ){

  # INFO: skip Unit transient states: activating, deactivating, maintenance, reloading, refreshing
  unless( defined( $signal_state->{ActiveState} ) && grep{ $_ eq $signal_state->{ActiveState} } ( 'active', 'inactive', 'failed' ) ){

    toggle_timeout_semaphore( 0, SEMAPHORE_MASK_service_PropertiesChanged ) ;

  	##warn( "WARNING: ignore transient signals. Return", "\n" ) ;
    return( 0 ) ;
  } ;

  toggle_timeout_semaphore( 1, SEMAPHORE_MASK_service_PropertiesChanged ) ;
}



sub handler_Reactor_timeout {

  $reactor->toggle_timeout( $reactor_timeout_obj, 0 ) ;

  unless( $timeout_semaphore > 0x0 ){

    return( 0 ) ;
  }

  $timeout_semaphore = 0x0 ;

  manage_transient_service() ;
}



sub watch_keyboard_events( @target_keysum_list ){

	my $device_handler = undef ;

	warn( "INFO: ", "working on device with [" . KEYBOARD_DEVICE_PATH . "] path", "\n" ) ;

	unless( defined( sysopen( $device_handler, KEYBOARD_DEVICE_PATH, Fcntl::O_RDONLY ) ) ){

		close( $device_handler ) ;

		warn( "ERROR: ", "can not open device with [" . KEYBOARD_DEVICE_PATH . "] path. Return", "\n" ) ;
		return( EXIT_CODE_do_not_restart ) ;
	} ;

	binmode( $device_handler ) ;

	my $sysread_buffer = undef ;

	my $target_keysum_string = join( '+', sort( @target_keysum_list ) ) ;

	my @active_keysum_list ;

	warn( "INFO: ", "waiting for key press [" . $target_keysum_string . "] combination", "\n" ) ;

	# INFO: Smartmatch is deprecated
	until( ( @active_keysum_list == @target_keysum_list ) && ( join( '+', sort( @active_keysum_list ) ) eq $target_keysum_string ) ){

		sysread( $device_handler, $sysread_buffer, 24 ) ;

		# INFO: /usr/include/linux/input.h: struct input_event { __kernel_ulong_t __sec; __kernel_ulong_t __usec; __u16 type; __u16 code; __s32 value; }
    my ( $sec, $usec, $type, $code, $value ) = unpack( 'QQSSi', $sysread_buffer ) ;

		unless( $type == 0x1 ){

			next ;
		} ;

		@active_keysum_list = grep{ $_ != $code } @active_keysum_list ;

		unless( $value >= 0x1 ){

			next ;
		} ;

		push( @active_keysum_list, $code ) ;
	} ;

	close( $device_handler ) ;

	warn( "INFO: ", "key press [" . $target_keysum_string . "] combination detected", "\n" ) ;
	return( EXIT_CODE_do_restart ) ;
}



sub manage_transient_service {

  if( $system_dbus_service_Unit_obj->ActiveState eq 'active' ){

    warn( "WARNING: ", "[" . $system_dbus_service_Unit_obj->Id . "] service in [" . $system_dbus_service_Unit_obj->ActiveState . "] state. Return", "\n" ) ;
    return( EXIT_CODE_do_restart ) ; # nothing to do. Wait for signals
  }

	unless( watch_keyboard_events( @twilight_hotkeys ) == EXIT_CODE_do_restart ){

		warn( "ERROR: ", "can not watch keyboard events. Exit", "\n" ) ;
		return( EXIT_CODE_do_not_restart ) ;
	} ;

	my $active_tty_name = undef ;

	eval{

  	$active_tty_name = $system_dbus_login1_obj->get_object( $system_dbus_login1_seat_auto_Seat_obj->ActiveSession->[1], 'org.freedesktop.login1.Session' )->TTY ;
	} ;

	if ( $@ ){

  	##warn( "ERROR: ", $@ ) ;
  	warn( "ERROR: ", $@, "Continue", "\n" ) ;
	}

	unless( defined( $active_tty_name ) ){

  	$active_tty_name = 'tty1' ;
  	warn( "WARNING: ", "can not detemine active tty device. Fallback to [" . $active_tty_name . "] device. Continue", "\n" ) ;
	} ;

	my ( $active_tty_id ) = ( $active_tty_name =~ /^.+(\d+)$/ ) ;

	my $available_tty_id = ( $system_dbus_login1_Manager_obj->NAutoVTs + 1 ) ;

	# INFO: openvt --verbose --console=7 --wait --login -- bash
	# INFO: ps --tty 7
	# INFO: use Fcntl ; my $flags = fcntl($filehandle, F_GETFL, 0)
	# INFO: assuming that [lsof] program does present
	while( ( grep{ $_ eq ( 'tty' . $available_tty_id ) } grep{ $_ ne '' } map{ $_->[6] } @{ $system_dbus_login1_Manager_obj->ListSessionsEx() } ) || ( system( 'lsof -w -- /dev/tty' . $available_tty_id ) ne '256' ) ){

  	warn( "INFO: ", "skip occupated tty with [" . $available_tty_id . "] id", "\n" ) ;
  	$available_tty_id += 1 ;
	} ;

	warn( "INFO: ", "working on TTY with [" . $available_tty_id . "] id", "\n" ) ;

	my $transient_service_properties = [

  	# [Unit]
  	[ 'Description', 'twilight: moonlight stream client' ] ,

		# StartLimitIntervalSec=10s
		# StartLimitBurst=2
		# BindsTo=network.target
		# After=network.target

  	# [Service]
  	##[ 'SyslogLevel', Net::DBus::dbus_int32( 7 ) ] ,

  	[ 'StandardOutput', 'tty' ] ,

  	# INFO: org.freedesktop.DBus.Error.InvalidArgs: Invalid StandardError setting: file:/run/TWILIGHT/moonlight/quiz.out
  	# INFO: BUG: connection to [file:] NOT allowed in transient unit
  	# [ 'StandardError', 'file:' . $var . '/quiz.out' ] ,

  	[ 'StandardInput', 'tty' ] ,

  	# INFO: assuming that [/dev/tty*] device exists
  	[ 'TTYPath', '/dev/tty' . $available_tty_id] ,

  	[ 'TTYReset', Net::DBus::dbus_boolean( 1 ) ] ,
  	# [ 'TTYVTDisallocate', Net::DBus::dbus_boolean( 1 ) ] ,
  	# [ 'TTYVHangup', Net::DBus::dbus_boolean( 1 ) ] ,

  	[ 'DynamicUser', Net::DBus::dbus_boolean( 1 ) ] ,
  	# [ 'User', 'moon30' ] ,
  	# [ 'Group', 'moon30' ] ,
  	# [ 'PAMName', 'moon30' ] ,
  	# INFO: PAMName= do sets ${XDG_RUNTIME_DIR}

  	# INFO: assuming that groups with sufficient permissions exists
  	[ 'SupplementaryGroups', [ 'video', 'audio', 'input' ] ] ,

  	[ 'RuntimeDirectory', [ SERVICE_RUNTIMEDIRECTORY ] ] ,
  	[ 'RuntimeDirectoryMode', Net::DBus::dbus_uint32( 448 ) ] ,
  	[ 'RuntimeDirectoryPreserve', 'restart' ] ,

  	[ 'WorkingDirectory', SERVICE_WORKINGDIRECTORY ] ,

  	[ 'Environment', [

# TODO: assuming that [vc4hdmi] device exists
# TODO: amixer --card 'Intel' controls
    	# INFO: alsa aware application (moonlight) employ the environment variables:
    	'ALSA_CTL_CARD=vc4hdmi' ,
    	'ALSA_PCM_CARD=vc4hdmi' ,

    	'MOONLIGHT_CONFIG_LOCATION=.config/Moonlight Game Streaming Project' ,
    	'MOONLIGHT_ARGS_FILEPATH=' . SERVICE_ENVIRONMENTFILE ,
    	$whiptail_menu_list[0] ,
  	] ] ,

  	[ 'EnvironmentFiles', [

    	# INFO: BUG: Specifiers (%t) does not available in transient unit
    	Net::DBus::dbus_struct( [ SERVICE_ENVIRONMENTFILE, Net::DBus::dbus_boolean( 1 ) ] ) ,
  	] ] ,

		# INFO: ExecCondition=nc -z '${SUNSHINE_HOST}' 47989

  	# INFO: ExecStartEx=: "+" "privileged", "!" "no-setuid", "!!" "ambient", ":" "no-env-expand", "-" "ignore-failure"
  	[ 'Type', 'exec' ] ,

  	[ 'ExecStartPre', [

    	Net::DBus::dbus_struct( [ 'mkdir', [ 'mkdir', '--verbose', '--parents', '${RUNTIME_DIRECTORY}/${MOONLIGHT_CONFIG_LOCATION}' ] , Net::DBus::dbus_boolean( 0 ) ] ) ,

    	Net::DBus::dbus_struct( [ 'cp', [ 'cp', '--verbose', '--recursive', '--no-target-directory', MOONLIGHT_SOURCE_CONFIG_LOCATION . '/${MOONLIGHT_CONFIG_LOCATION}', '${RUNTIME_DIRECTORY}/${MOONLIGHT_CONFIG_LOCATION}' ] , Net::DBus::dbus_boolean( 0 ) ] ) ,Net::DBus::dbus_struct( [ 'chmod', [ 'chmod', '--verbose', '0600', '${RUNTIME_DIRECTORY}/${MOONLIGHT_CONFIG_LOCATION}/Moonlight.conf' ] , Net::DBus::dbus_boolean( 1 ) ] ) ,

			# INFO: stty
			# INFO: tput civis / tput cnorm
    	Net::DBus::dbus_struct( [ 'chvt', [ 'chvt', $available_tty_id ] , Net::DBus::dbus_boolean( 0 ) ] ) ,
    	##Net::DBus::dbus_struct( [ 'sh', [ 'sh', '-c', 'test $( tty ) = \'/dev/tty' . $available_tty_id . '\' || chvt ' . $available_tty_id ] , Net::DBus::dbus_boolean( 0 ) ] ) ,

			##Net::DBus::dbus_struct( [ 'amixer', [ 'amixer' ] , Net::DBus::dbus_boolean( 1 ) ] ) ,
    	##Net::DBus::dbus_struct( [ 'sleep', [ 'sleep', '10' ] , Net::DBus::dbus_boolean( 1 ) ] ) ,


    	Net::DBus::dbus_struct( [ 'sh', [ 'sh', '-c', 'test ! -w ${MOONLIGHT_ARGS_FILEPATH} || 2>${MOONLIGHT_ARGS_FILEPATH} whiptail --clear --fullbuttons --backtitle \'' . WHIPTAIL_MENU_BACKTITLE . '\' --title \'' . WHIPTAIL_MENU_TITLE . '\' --menu --notags -- \'' . WHIPTAIL_MENU_TEXT . '\' 20 50 10 ' . join( ' ',map{ '\'' . $_ . '\'' } @whiptail_menu_list ) ] , Net::DBus::dbus_boolean( 0 ) ] ) ,

  	# [ 'ExecStartPost', [

    	Net::DBus::dbus_struct( [ 'amixer', [ 'amixer', '--card', '${ALSA_CTL_CARD}', 'cset', 'name=\'PCM Playback Volume\'', '255' ] , Net::DBus::dbus_boolean( 1 ) ] ) ,

    	Net::DBus::dbus_struct( [ 'sh', [ 'sh', '-c', 'test -w ${MOONLIGHT_ARGS_FILEPATH} || touch ${MOONLIGHT_ARGS_FILEPATH}' ] , Net::DBus::dbus_boolean( 0 ) ] ) ,
  	# ] ] ,
  	] ] ,

  	[ 'ExecStart', [

			# INFO: kill -SIGTERM -501
			# INFO: Ctrl+Alt+Shift+Z - Toggle mouse and keyboard capture
			# INFO: Ctrl+Alt+Shift+M - Toggle mouse mode (pointer capture or direct control)
			# INFO: Ctrl+Alt+Shift+C - Toggle local cursor display in remote desktop mouse mode (remote cursor will always show up due to GameStream limitations)
			# INFO: Ctrl+Alt+Shift+L - Toggle locking the mouse pointer to the video area (requires "Optimize mouse for remote desktop instead of games" checkbox enabled)
    	Net::DBus::dbus_struct( [ 'sh', [ 'sh', '-c', 'whiptail --clear --fullbuttons --msgbox -- "moonligth-qt! ${MOONLIGHT_STREAM_ARGS}" 20 50' ] , Net::DBus::dbus_boolean( 1 ) ] ) ,
			# INFO: SIGSTOP: prog hangs but service running
			# INFO: 16: prog exits with 16
			# INFO: 15: prog does not exit, wait for user QUIT and THEN exit with 15
			# INFO: 14: prog exits with 14
			# INFO: 13: prog does not react
			# INFO: Main process exited, code=killed, status=12/USR2
			# INFO: Main process exited, code=killed, status=11/SEGV
			# INFO: Main process exited, code=killed, status=10/USR1
			# INFO: Main process exited, code=killed, status=8/FPE
			# INFO: Main process exited, code=killed, status=7/BUS
  	] ] ,

		# TimeoutStopSec=10s

  	[ 'ExecStopPostEx', [

    	Net::DBus::dbus_struct( [ 'sh', [ 'sh', '-c', 'test ${SERVICE_RESULT} = \'success\' || chvt --console=/dev/tty' . $available_tty_id . ' ' . $active_tty_id ] , [ 'privileged' ] ] ) ,
  	] ] ,

  	# INFO: KillSignal=SIGTERM
  	# INFO: SIGCONT after KillSignal
  	# INFO: SendSIGKILL=false
  	[ 'SendSIGHUP', Net::DBus::dbus_boolean( 1 ) ] ,
  	# INFO: FinalKillSignal=SIGKILL

  	[ 'Restart', 'on-success' ] ,
  	# RestartSec=10s
	] ;

	eval{

  	$system_dbus_systemd1_Manager_obj->ResetFailedUnit( MOONLIGHT_SERVICE_ID ) ;
	} ;

	if ( $@ ){

  	warn( "ERROR: ", $@, "Continue", "\n" ) ;
	}

	warn( "ACTION: ", "start [" . $system_dbus_service_Unit_obj->Id . "] service", "\n" ) ;

# TODO: org.freedesktop.systemd1.UnitExists: Unit twilight-moonlight-transient.service was already loaded or has a fragment file.
	$system_dbus_systemd1_Manager_obj->StartTransientUnit( MOONLIGHT_SERVICE_ID, 'replace', $transient_service_properties, [] ) ;

	return( EXIT_CODE_do_restart ) ;
} ;
```